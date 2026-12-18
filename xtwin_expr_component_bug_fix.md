# `xtwin_expr` 1.0.139 组件级表达式失效根因与修复说明

对应故障报告：`xtwin_expr_component_bug_report.md`

## 一、结论

- **问题 1（启动加载遗漏 `/components/` 表达式）**：确认为代码缺陷，已在 `xtwin-expr`（`feature/V3R5/C018`，commit `829ff02`，包版本 `xtwin_expr-1.0.149-release`）修复并验证。
- **问题 2（手工触发后 NATS 无输出）**：**不是**输出链路或测点名转换 Bug，整条链路（`xtwin_expr -> NATS xstrategy -> xanole -> Redis -> ClickHouse`）在 `1.0.139` 上本身正常；报告“证据 3”最可能源于调用了预览接口（或 `grep` 过滤掉了关键日志）叠加抓包时长短于心跳周期。

---

## 二、问题根因

### 1. 启动阶段组件级表达式构建为 0（真 Bug）

1. `xtwin_expr` 启动拉取全量 `Twin` 时（`internal/metaverse/loaders/rpc/grpc_loader.go`），`LookupRequest` 指定了 `Fields: ["name"]`。
2. `xtwin` 将组件存放在 `properties` 的 `_component_*` 字段中，只要请求传入了非空 `fields`，`ParseFields` 会过滤掉 `_component_*`，导致返回的 `Components` 为 `nil`。
3. 表达式校验 `IsInstanceExpressionValid` 在 `components[name.Component]` 为空时直接返回 `false`，且 `controller.go` 此前将其静默跳过，因此所有 `/components/` 实例表达式在启动/重载时均未构建任务。
4. 该问题为历史潜伏缺陷（自 `v1.0.57` 引入），之前若节点通过 `Watch ADDED` 拿到完整 `Twin` 或在运行期保存过表达式会被掩盖。

### 2. 证据 3 中“有 `build job` 但无 NATS 输出”（非 Bug）

- **已证伪**：在 mock 环境的 `1.0.139` 上用原值 `expr: "2"` 重新 `PUT` `0_2157/components/3#5/properties/1_926_0/expression`，NATS `xstrategy` 立即发出 `resource_id: "0_2157_1_926_3#5"`（带 `__pass-through__: "true"`），Redis 按 ~60s 持续刷新，ClickHouse `__dts__` 同步更新。核查 `xanole.hosts` 中 `0_2157` 绑定的 3 个 `PlugAndPlay` 模板，也未绑定 `5#1`/`5#2` 或 `1#`/`2#`/`3#` 表达式测点，不会被 `xbt_value_r14_drop` 丢弃。
- **现象解释**：
  1. **最可能调用了预览接口**：全仓只有两处调用 `buildJob`。真正保存（`PUT`）会连续打印 `modify node`、`build job:`、`set job`、`schedule task` 四行；而预览接口 `PreviewExpressionResult` 只打印 `build job:` 并执行一次 `EvaluateOnce`（不注册任务、不调度、不发 NATS），同时会触发上游订阅，数秒后同样打印 `send watch metrics:`——与报告证据 3 日志形态完全一致（除非贴日志时 `grep` 掉了其余三行）。
  2. **抓包短于心跳周期**：`outputs/nats` 配置 `heartbeat_interval = 60s`，数值未变化时 28 秒抓包可能错过心跳。
  3. **附带说明**：若仅调用 `POST enable_expression` 传 `Specify`，因内存中 `spec.stage` 已是 `Specify`（仅 `expression == nil`），`node.go` 会直接 `return`（但该路径不会打印 `build job:`）。

---

## 三、修复方案

在 `xtwin-expr` 的 `internal/expr/biz/controller.go`（及对应单测 `controller_test.go`）中改动如下：

1. **启动按需补齐组件**：`loadExpressions` 在校验前收集缺少 `Components` 且存在非 `WINDOWED` 组件级实例表达式的节点，在锁外按批（每批 200）调用 `BatchGetTwins` 补齐 `Components`。遇到 `NotFound` 时自动二分隔离，避免单个已删除 `Twin` 拖垮整批；写回时仅在 `len(node.Components) == 0` 时写入，避免覆盖更新的 `Watch` 数据。
2. **同步组件变更**：`handleModifyNode` 收到完整 `Twin` 更新（`ld.Twin != nil`）时同步刷新 `node.Components`。
3. **显性告警**：`loadExpressions` 与 `loadNodeExpressions` 跳过无效实例表达式时改为记录 `WARN`（批量加载打印前 20 条明细 + 1 条汇总），避免静默失败。
4. **单元测试**：补充按需补齐、`NotFound` 二分与取消、以及 `handleModifyNode` 组件同步单测，均通过 `go test` / `go vet` / `go build`。

---

## 四、验证结果

- **`dev216`（`1.0.149`）**：新建有效/无效两条临时组件表达式并重启，确认有效表达式自动补齐组件、正常调度并输出到 NATS `xstrategy`，无效表达式打印 `WARN` 跳过；验证后已清理并恢复。
- **现场 mock 环境（`1.0.149`）**：
  - 库中 261 条 `/components/` 表达式（125 台设备）里，10 台设备在 `xtwin.vertex` 中已不存在（18 条孤儿记录）；实际存在的 **115 台设备 / 243 条** 表达式启动时全部完成补齐并构建（`hydrated 115 nodes`，`build job` 243/243，跳过 0 条）。
  - `0_2157` 有常量或 `default: 0` 的 8 条组件测点（`1#1`、`1#2`、`2#1`、`2#2`、`3#1`、`3#2`、`3#4`、`3#5`）在 Redis（8/8）与 ClickHouse（抽查 6/6）均从 `2026-12-14` 恢复为实时更新。
  - `5#1`、`5#2`（及 `3#3`）因 `default: null` 且 mock 无 `0_1262~0_1265` 实时采集，当前报源测点未找到，属预期；任务已正常调度且源测点名解析正确。

---

## 五、现场升级与验收建议

1. **主备均升级**至 `xtwin_expr-1.0.149-release`（避免主备切换退回旧版）。如需复核原报告“证据 3”，可先在主节点执行：
   ```bash
   grep -E '2026-12-18T13:5[12].*(modify node 0_2157|build job: 0_2157|set job 0_2157|schedule task 0_2157)' /opt/log/xtwin-expr.log
   ```
2. **升级后确认**：
   - 日志出现 `hydrateNodeComponents`，`/components/` 的 `build job` 数量与在库设备一致（mock 为 243 条，非 261 条）。
   - 等待 1~2 分钟（跨过 60s 心跳）及下一个 5 分钟 ClickHouse 落库，确认 `0_2157` 的 `5#1`/`5#2`、`3#1~3#4` 等数值和 `__dts__` 恢复实时更新。
   - 注：新包日志中出现的 `loadExpressions: skipped 705 invalid instance expressions` 为非 `/components/` 历史旧表达式（含把 `#` 写在 `properties` 段的旧格式等），原本就会被静默跳过，属正常显性提示。
3. **回退临时覆盖**：确认上述测点恢复实时更新后，再按原故障报告回退现场的 5 个临时 `Specify` 覆盖。

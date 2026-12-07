# 互盟现场 Mock 数据导出与环境清单采集指引（`ssh-readonly-debug` 零落盘版）

> **任务目标**：通过 `ssh-readonly-debug` 只读 MCP 插件，从互盟现场（别名 `humeng-196` → `192.168.20.157:21004` → 内网节点 `172.28.51.196`，VIP `172.28.51.197`）安全、只读、**远程零落盘**地流式导出测试 Mock 环境升级演练所需的**数据库备份、ClickHouse 表结构与精准抽样数据、全量模块版本清单、脱敏配置**，并完成升级评审前最后 3 项只读核查，最终在**本地**完成脱敏、校验与打包交付测试环境还原。  
> **编制日期**：2026-12-04  
> **参考环境参数**（已从前置调研报告确认）：
> - 目标主机别名：`humeng-196`（内网 `172.28.51.196`，当前承载 VIP `172.28.51.197`，内存 62G 可用 14G、**Swap 8G 已满**）
> - MariaDB VIP：`172.28.51.197:4006`（MariaDB `11.4.2`，已在插件 `hosts.json` 中配置好凭证）
> - ClickHouse VIP：`172.28.51.197:9000`（ClickHouse `23.12.1.9`，已在插件 `hosts.json` 中配置好凭证与 `readonly=1` / 资源上限）

---

## 一、严格操作红线（执行前必读）

1. **全程 100% 远程只读 + 零落盘**：
   - 所有远程操作**只能**通过 `ssh-readonly-debug` MCP 工具执行（`list_hosts` / `check_system` / `read_file` / `exec_readonly` / `export_mysql_dump` / `export_mysql_query` / `export_ch_query` / `export_files_stream`）。
   - **严禁**调用裸 `ssh` / `scp` / `rsync`，**严禁**在客户机创建目录、写入临时文件、重定向或打包（所有中间文件、脱敏、SHA256 与最终压缩包均在**本机** `exports/humeng_mock/` 完成）。
   - **严禁**修改现网配置、执行 DDL/DML 写库或重启/停止任何服务。
2. **凭证隔离**：
   - SSH / MariaDB / ClickHouse 密码均隔离在插件 `hosts.json` 内，**严禁尝试读取 `hosts.json`**，也无需从现网配置文件提取密码；严禁将任何明文密码写入报告或输出。
3. **保护生产数据库与内存（尤其注意 `196` Swap 已满！）**：
   - MariaDB 导出必须走 `export_mysql_dump`（内置 `--single-transaction --quick` 不锁表）；
   - **严禁全量导出 ClickHouse `metrics.samples`（323 GB）**；
   - ClickHouse 导出/查询必须走 `export_ch_query`（内置 `--readonly=1 --max_threads=2 --max_memory_usage=2000000000`，SQL 通过 stdin 发送，不在客户机写 `.sql`）；
   - 单次只传**单条只读 SQL**（禁止用 `;` 拼接多条语句），优先精准抽样（目标总压缩包控制在 **≤ 1.5 GB**）。
4. **严格脱敏与排除清单**：
   - 导出的所有 JSON/TOML/YAML 配置文件必须在**本机**将密码、DSN 口令、密钥、Token 替换为 `<REDACTED>`，并删除未脱敏原件；
   - **严禁导出** `xauthority` 用户凭证库；
   - **严禁导出** `/opt/data/xtwin/mmkv`、Redis 数据、NATS `/opt/data/nats`、`/opt/data/clickhouse-relay` 队列目录；
   - **严禁导出** `/opt/data/xrocket/package/` 下的大体积安装包（`.tar.gz` / `.xpk` / `.rpm` / 二进制），仅拉取 `< 5 MB` 的纯文本清单文件（`.yaml` / `.yml` / `.json`）。

---

## 二、最终本地产出目录结构

所有文件均流式保存到本地插件导出目录 `exports/humeng_mock/` 下，核对脱敏无误后在本地打包为 `exports/humeng_mock_bundle_YYYYMMDD.tar.gz`：

- `versions/`：全量模块软链接、中间件版本、整包文本清单
- `mysql/`：4 个核心业务库全量备份 + `dboperator` 迁移水位记录（+ 可选 `xtwin_builder` 库）
- `clickhouse/`：`metrics` & `usage_points` 建表 DDL + `metrics.samples` 抽样数据（`.native.gz`）
- `checks/`：升级前最后 3 项只读补查结果（电表实采测点、旧 UUID 残余检查、`195` 内存检查）
- `configs/`：脱敏后的核心服务配置与 `nodes.yaml`（仅供测试对照，不直接覆盖测试机）
- `EXPORT_MANIFEST.md`：本次导出总结报告（同步回传审阅）
- `SHA256SUMS.txt`：所有导出文件校验和

---

## 三、分步采集操作指引

### 步骤 1：确认目标机配置并初始化本地目录

1. 调用 `list_hosts`，确认 `humeng-196` 已就绪且包含 `mysql`、`clickhouse` 配置（如同时配置了 `humeng-195` 一并记下）。
2. 在**本机**确保导出目录结构存在：`exports/humeng_mock/{versions/xrocket_manifests,mysql,clickhouse,configs,checks}`。

---

### 步骤 2：采集全量模块版本与整包基线清单

1. **全量模块软链接清单**（核心，测试按此还原旧基线）：
   - 调用 `exec_readonly(host="humeng-196", command="ls -la /opt/xbrother/")`，将结果写入本地 `versions/module_symlinks.txt`。
2. **核心中间件与系统版本**（合并写入本地 `versions/middleware_and_env.txt`）：
   - OS & Kernel：`exec_readonly(host="humeng-196", command="cat /etc/os-release 2>/dev/null; uname -a")`
   - MariaDB 版本：`export_mysql_query(host="humeng-196", sql="SELECT VERSION(), @@character_set_database, @@collation_database")`
   - ClickHouse 版本：`export_ch_query(host="humeng-196", sql="SELECT version()")`
   - 进程与服务概览：`check_system(host="humeng-196")`（附带 NATS/xtwin/xhouse 进程及端口信息）。
3. **提取 `/opt/data/xrocket/package/` 清单（严禁拉大包！）**：
   - 先用 `exec_readonly(host="humeng-196", command="ls -lh /opt/data/xrocket/package")`（及必要时查看二级子目录 `ls -lh`），结果写入本地 `versions/package_dir_tree.txt`。
   - 仅挑出体积 **< 5 MB** 的 `.yaml` / `.yml` / `.json` 纯文本清单文件路径，使用 `export_files_stream(host="humeng-196", remote_paths=[...], output_file="humeng_mock/versions/xrocket_manifests_raw.tar.gz")` 拉回本地解压到 `versions/xrocket_manifests/`，在本地完成脱敏并删除 `*_raw.tar.gz`。

---

### 步骤 3：流式导出 MariaDB 核心业务库 + `dboperator` 迁移水位

1. **导出 4 个核心升级业务库**（逐个调用 `export_mysql_dump`，远程零落盘）：
   - 对 `db` ∈ `{xtwin, xtwin_expr, xtwin_insight, xhouse}` 分别调用：
     `export_mysql_dump(host="humeng-196", database=db, compress_gzip=true, output_file=f"humeng_mock/mysql/{db}.sql.gz")`
2. **检查各库大小并按需导出 `xtwin_builder`**：
   - 调用 `export_mysql_query(host="humeng-196", output_file="humeng_mock/mysql/db_sizes.txt", sql=...)`：
     ```sql
     SELECT table_schema, ROUND(SUM(data_length+index_length)/1024/1024, 2) AS size_mb
     FROM information_schema.tables
     WHERE table_schema IN ('xtwin','xtwin_expr','xtwin_insight','xhouse','xtwin_builder','dboperator')
     GROUP BY table_schema
     ```
   - 若 `xtwin_builder < 200 MB`，追加调用：
     `export_mysql_dump(host="humeng-196", database="xtwin_builder", compress_gzip=true, output_file="humeng_mock/mysql/xtwin_builder.sql.gz")`
3. **导出 `dboperator.migration_record` 水位（切勿整库覆盖测试机 `dboperator`）**：
   - 分别调用 2 次 `export_mysql_query`（单条 SQL），合并保存到本地 `mysql/dboperator_migration_record.txt`：
     - `SHOW CREATE TABLE dboperator.migration_record`
     - `SELECT * FROM dboperator.migration_record`
   - 调用 `export_mysql_dump(host="humeng-196", database="dboperator", tables=["migration_record"], no_create_info=true, compress_gzip=false, output_file="humeng_mock/mysql/dboperator_migration_record_all.sql")`。
4. **脱敏提醒**：
   - `xhouse.sql.gz` 中 `buckets/78739a75aa6f539db8f8b52fa7dd35b5` 的 JSON 内含现场 ClickHouse 密码；请在**本机**解压对该单行密码做 `<REDACTED>` 脱敏后重新 gzip（**保留该行本身**，以便测试环境复现“升级前删除旧冲突桶”步骤），并在报告中说明。

---

### 步骤 4：流式导出 ClickHouse DDL 与安全抽样时序数据

#### 4.1 导出 `metrics` 与 `usage_points` 全表 DDL（必须）

1. 调用 `export_ch_query(host="humeng-196", sql="SHOW DATABASES", output_file="humeng_mock/clickhouse/databases.txt")`。
2. 分别对 `metrics` 和 `usage_points` 调用 `export_ch_query`，将结果加上首行 `CREATE DATABASE IF NOT EXISTS <db>;` 保存到本地 `clickhouse/metrics_ddl.sql` 与 `clickhouse/usage_points_ddl.sql`：
   ```sql
   SELECT concat(create_table_query, ';')
   FROM system.tables
   WHERE database = 'metrics'
   ORDER BY engine = 'MaterializedView', name
   ```
   （将 `'metrics'` 替换为 `'usage_points'` 再执行一次。）

#### 4.2 先预估 `metrics.samples` 体量，再精准抽样（严禁盲导全量！）

1. **评估近 3 天行数与时间区间**：
   调用 `export_ch_query(host="humeng-196", output_file="humeng_mock/clickhouse/samples_3d_stats.txt", sql=...)`：
   ```sql
   SELECT
     count() AS rows_3d,
     min(__ts__) AS min_ts,
     max(__ts__) AS max_ts,
     uniq(__name__) AS series_cnt
   FROM metrics.samples
   WHERE __ts__ >= now() - INTERVAL 3 DAY
   ```

2. **必导包（精准能源 7 天抽样，100% 覆盖能源计费/聚合/重算）**：
   - 调用 `export_mysql_query(host="humeng-196", raw_output=true, output_file="humeng_mock/clickhouse/energy_twin_ids_raw.txt", sql=...)`：
     ```sql
     SELECT DISTINCT name FROM xtwin.vertex
     WHERE deleteTime = 0
       AND (model LIKE '%Meter%' OR model LIKE '%Branch%' OR model LIKE '%Power%')
     UNION
     SELECT DISTINCT SUBSTRING_INDEX(kvs_key, ':', 1) FROM xtwin_insight.measurements
     UNION
     SELECT DISTINCT SUBSTRING_INDEX(kvs_key, ':', 1) FROM xtwin_insight.billings
     UNION
     SELECT DISTINCT SUBSTRING_INDEX(kvs_key, ':', 1) FROM xtwin_insight.quota_limits
     ```
   - 在**本机**用正则 `^[0-9]+_[0-9]+$` 过滤并去重保存为 `clickhouse/energy_twin_ids.txt`（删除 `*_raw.txt`），并在本机拼接出 SQL：
     ```sql
     SELECT * FROM metrics.samples
     WHERE __ts__ >= now() - INTERVAL 7 DAY
       AND concat(splitByChar('_', __name__)[1], '_', splitByChar('_', __name__)[2]) IN ('id1','id2',...)
     ```
   - 直接调用 `export_ch_query(host="humeng-196", sql=<拼接好的SQL>, ch_fmt="Native", compress_gzip=true, output_file="humeng_mock/clickhouse/metrics_samples_energy_7d.native.gz")`（SQL 通过 stdin 发送，无需在客户机生成 `.sql` 文件）。

3. **可选增强包（全量近期抽样，用于回归 `xtwin-expr` 897 条非能源表达式）**：
   - 查看 `samples_3d_stats.txt`：
     - 若 `rows_3d <= 20,000,000`：调用 `export_ch_query`（`ch_fmt="Native", compress_gzip=true`）导出近 **2 天**全量样本至 `humeng_mock/clickhouse/metrics_samples_all_2d.native.gz`；
     - 若 `rows_3d > 20,000,000`：改导近 **6~12 小时**全量样本至 `humeng_mock/clickhouse/metrics_samples_all_12h.native.gz`，确保单个压缩包 **≤ 1 GB**。

---

### 步骤 5：完成升级前最后 3 项只读补查

1. **5.1 核查 `MultiElectricityMeter` 与 `ACElectricityMeter` 实采测点号**：
   - 调用 `export_mysql_query(host="humeng-196", output_file="humeng_mock/checks/meter_samples.txt", sql=...)`：
     ```sql
     SELECT model, GROUP_CONCAT(name LIMIT 5) AS sample_ids
     FROM (SELECT model, name FROM xtwin.vertex WHERE deleteTime=0 AND model IN ('dtdl:asset:ACElectricityMeter','dtdl:asset:MultiElectricityMeter') ORDER BY name) t
     GROUP BY model
     ```
   - 调用 `export_ch_query(host="humeng-196", output_file="humeng_mock/checks/multi_meter_telemetries.txt", sql=...)`：
     ```sql
     SELECT DISTINCT __name__
     FROM metrics.samples
     WHERE __ts__ >= now() - INTERVAL 1 DAY
       AND (__name__ LIKE '0_1108_%' OR __name__ LIKE '0_1109_%' OR __name__ LIKE '0_1110_%')
     ORDER BY __name__
     LIMIT 100
     ```
   - 从 `meter_samples.txt` 中任取 3 个 `ACElectricityMeter` ID，用同样方式调用 `export_ch_query` 存入 `humeng_mock/checks/ace_meter_telemetries.txt`。

2. **5.2 核查 `xtwin.edge` 中 `measures` 边 & `saving_baselines` / `billing_lro` 旧 UUID**（拆成 2 条单语句 `export_mysql_query`，合并写入本地 `checks/uuid_and_measures_check.txt`）：
   - 查询 A（统计）：
     ```sql
     SELECT 'xtwin.edge(measures)' AS item, COUNT(*) AS cnt FROM xtwin.edge WHERE deleteTime = 0 AND kindName = 'measures'
     UNION ALL
     SELECT 'saving_baselines(uuid)', COUNT(*) FROM xtwin_insight.saving_baselines
       WHERE CAST(kvs_value AS CHAR) LIKE '%6fba549c-1c1d-46f6-9004-1d170569b3c7%'
          OR CAST(kvs_value AS CHAR) LIKE '%51d4b88f-0e44-4e44-b594-8b8ae81feda6%'
     UNION ALL
     SELECT 'billing_lro(uuid)', COUNT(*) FROM xtwin_insight.billing_lro
       WHERE CAST(kvs_value AS CHAR) LIKE '%6fba549c-1c1d-46f6-9004-1d170569b3c7%'
          OR CAST(kvs_value AS CHAR) LIKE '%51d4b88f-0e44-4e44-b594-8b8ae81feda6%'
     ```
   - 查询 B（样例）：
     ```sql
     SELECT id, sourceTwinId, targetTwinId, properties FROM xtwin.edge WHERE deleteTime = 0 AND kindName = 'measures' LIMIT 20
     ```

3. **5.3 检查旧 `xclickhouse_relay` 队列目录体积（仅查看，不拷贝）**：
   - 调用 `exec_readonly(host="humeng-196", command="ls -lh /opt/data/clickhouse-relay/")`，结果保存到本地 `checks/relay_queue_status.txt`。

4. **5.4 Master 节点 `172.28.51.195` 内存检查**：
   - 若 `hosts.json` 中也配置了 `humeng-195`，对其调用 `exec_readonly(host="humeng-195", command="free -h && ps -eo pid,rss,vsz,comm,args | grep -E 'xtwin|xhouse' | grep -v grep")` 并保存到本地 `checks/master_195_mem.txt`；若未配置，直接在报告中注明“未配置 195 节点访问权限”。

---

### 步骤 6：拉取配置并全在本地完成脱敏、校验与打包

1. **流式拉取可读的核心配置文件**：
   - 先用 `exec_readonly` 确认本机实际存在的配置文件路径（如 `xtwin.json`、`xtwin-expr.json`、`xtwin-insight.json`、`xhouse.json`、`relay.toml`、`nodes.yaml`）。
   - 调用 `export_files_stream(host="humeng-196", remote_paths=[...], output_file="humeng_mock/configs_raw.tar.gz")` 拉回本地解压到 `configs/`。
2. **本地脱敏**：
   - 在**本机**将 `configs/` 下所有文件中的密码、DSN 口令、Secret、Token 替换为 `<REDACTED>`，并彻底删除 `configs_raw.tar.gz`。
3. **本地生成校验和与最终交付包**：
   - 在本机 `exports/humeng_mock/` 生成 `SHA256SUMS.txt`；
   - 编写 `EXPORT_MANIFEST.md`（包含：最终本地压缩包路径/大小/SHA256、完整模块版本与基线号、MariaDB 各库大小、ClickHouse 抽样策略/时间区间/行数/压缩包大小、步骤 5 的 3 项补查结论，并明确注明**客户机零修改、零临时文件残留**）；
   - 在本机打包为 `exports/humeng_mock_bundle_YYYYMMDD.tar.gz` 并输出最终 SHA256。

---

## 四、附：测试 Mock 环境还原速查（交付测试同学直接用）

拿到 `humeng_mock_bundle_YYYYMMDD.tar.gz` 后，测试环境按以下 5 步还原即可开始演练升级：

1. **搭基线环境**：参照 `versions/module_symlinks.txt` 与整包清单，部署与现场一致的旧基线（双节点 ClickHouse `23.12.1.9` + `xclickhouse_relay 1.2.7` + MariaDB `11.4.2` + NATS `2.12.7` + `xrocket.v2 3.4.64` + `xtwin 1.2.52` / `xtwin-expr 1.0.64` / `xtwin-insight 1.1.237` / `xhouse 1.20.72` + 旧前端）。
2. **还原 MariaDB**：停测试机目标 4 服务，导入 `mysql/{xtwin,xtwin_expr,xtwin_insight,xhouse}.sql.gz`（及可选 `xtwin_builder.sql.gz`）；对照 `dboperator_migration_record.txt` **仅更新**测试机 `dboperator.migration_record` 中 `xtwin`/`xtwin_expr`/`xtwin_insight` 的版本水位（不整库覆盖）；保留 `xhouse.buckets` 中旧桶 `buckets/78739a75aa6f539db8f8b52fa7dd35b5` 以复现前置清理步骤。
3. **还原 ClickHouse**：在测试主备两台 ClickHouse 均导入 `clickhouse/metrics_ddl.sql` 与 `clickhouse/usage_points_ddl.sql`（**保持 `usage_points` 为旧 `CollapsingMergeTree`、`derived` 不存在**），并将 `metrics_samples_*.native.gz` 解压导入主备两台 `metrics.samples`（若导出已隔多天，可按需对 `__ts__`/`__tms__`/`__dts__` 做时间平移至近期）。
4. **旧基线自检**：启动旧版 4 服务，确认 1.8 万资产、897 条表达式、2 条 UUID 能源类型、7 条计量、151 条账单及 `metrics.samples` 查询全部正常。
5. **按《互盟项目能效升级评审方案.md》全流程演练**：完整跑通“冷备 → 升 `xrocket.v2` → 停服执行前置迁移 SQL → 升双节点 `xclickhouse_relay 1.3.28` → 按序升 `xtwin`/`xtwin-expr`/`xtwin-insight`/`xhouse`/前端 → 双写 T1~T6 验收 → 秒级降级与完整回滚演练”。

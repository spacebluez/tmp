# 互盟现场 Mock 数据导出与环境清单采集指引（给外网 Agent 执行）

> **任务目标**：从互盟现场（`192.168.20.157:21004` → 内网节点 `172.28.51.196`，VIP `172.28.51.197`）安全、只读地导出测试 Mock 环境升级演练所需的**数据库备份、ClickHouse 表结构与精准抽样数据、全量模块版本清单、脱敏配置**，并顺手完成升级评审前最后 3 项只读核查，最终汇总打包交付测试环境还原。  
> **编制日期**：2026-12-04  
> **参考环境参数**（已从前置调研报告确认）：
> - 本机（`slave`）：`172.28.51.196`（当前承载 VIP `172.28.51.197`，`/opt/data` 可用 `1.8T`，内存 62G 可用 14G、**Swap 8G 已满**）
> - MariaDB VIP：`172.28.51.197:4006`（MariaDB `11.4.2`，账号 `gj`）
> - ClickHouse VIP：`172.28.51.197:9000`（ClickHouse `23.12.1.9`，账号 `gj`）
> - 工具路径：`/opt/xbrother/bin/mysqldump`、`/opt/xbrother/bin/mysql`、`/opt/xbrother/bin/clickhouse-client`

---

## 一、严格操作红线（执行前必读）

1. **全程 100% 只读**：严禁修改任何现网配置文件、严禁执行 DDL/DML 写库、严禁重启或停止任何服务。
2. **禁止占用根分区**：所有导出临时文件与最终压缩包必须放在 `/opt/data/export_humeng_mock/` 与 `/opt/data/` 下，**严禁写到 `/` 或 `/tmp`**。
3. **保护生产数据库与内存（尤其注意 `196` Swap 已满！）**：
   - MariaDB 导出必须加 `--single-transaction --quick`，**严禁锁表**；
   - **严禁全量导出 ClickHouse `metrics.samples`（323 GB）**；
   - 所有 ClickHouse 导出/查询语句**必须附加资源上限** `SETTINGS max_threads = 2, max_memory_usage = 2000000000`（限 2 线程、2 GB 内存），防止引发生产 ClickHouse OOM；
   - 优先导出精准抽样数据（目标总压缩包控制在 **≤ 1.5 GB**）。
4. **严格脱敏与排除清单**：
   - 导出的所有 JSON/TOML/YAML 配置文件必须将密码、密钥、Token 替换为 `<REDACTED>`；
   - **严禁导出** `xauthority` 用户凭证库；
   - **严禁拷贝** `/opt/data/xtwin/mmkv`、Redis 数据、NATS `/opt/data/nats`、`/opt/data/clickhouse-relay` 队列目录；
   - **严禁拷贝** `/opt/data/xrocket/package/` 下的大体积安装包（`.tar.gz` / `.xpk` / `.rpm` / 二进制），只提取 `< 5 MB` 的纯文本清单文件（`.yaml` / `.yml` / `.json`）。
5. **密码获取方式**：从本机可读的业务配置文件（如 `/opt/xbrother/xhouse/config/xhouse.json` 或 `/opt/xbrother/xtwin_insight/config/xtwin-insight.json`）在内存变量中读取 `gj` 的 MariaDB / ClickHouse 密码使用，**切勿将明文密码写入任何报告、日志或输出文档**。

---

## 二、最终产出目录结构

请在 `/opt/data/export_humeng_mock/` 下按如下结构采集完毕，核对无误后打成单包 `/opt/data/humeng_mock_bundle_YYYYMMDD.tar.gz`：

- `versions/`：全量模块软链接、中间件版本、整包文本清单、`monit` 拓扑
- `mysql/`：4 个核心业务库全量备份 + `dboperator` 迁移水位记录（+ 可选 `xtwin_builder` 库）
- `clickhouse/`：`metrics` & `usage_points` 建表 DDL + `metrics.samples` 抽样数据（`.native.gz`）
- `checks/`：升级前最后 3 项只读补查结果（电表实采测点、旧 UUID 残余检查、`195` 内存检查）
- `configs/`：脱敏后的核心服务配置与 `nodes.yaml`（仅供测试对照，不直接覆盖测试机）
- `EXPORT_MANIFEST.md`：本次导出总结报告（同步回传一份给内网 Agent 审阅）
- `SHA256SUMS.txt`：所有导出文件校验和

---

## 三、分步采集操作指引

### 步骤 1：初始化导出目录并读取数据库凭证（仅驻留当前 Shell 内存）

```bash
export EXPORT_DIR="/opt/data/export_humeng_mock"
mkdir -p "${EXPORT_DIR}"/{versions/xrocket_manifests,mysql,clickhouse,configs,checks}
cd "${EXPORT_DIR}"

# 提示：请外网 Agent 从现网配置文件读取 MariaDB 与 ClickHouse 的 gj 密码存入临时环境变量
# （严禁回显或写入任何文本文件）：
# MYSQL_HOST="172.28.51.197"; MYSQL_PORT="4006"; MYSQL_USER="gj"
# CH_HOST="172.28.51.197";    CH_PORT="9000";    CH_USER="gj"
```

---

### 步骤 2：采集全量模块版本与整包基线清单（供测试一键对齐旧基线）

```bash
# 2.1 全量模块软链接清单（核心！测试按此还原升级前基线）
ls -la /opt/xbrother/ > "${EXPORT_DIR}/versions/module_symlinks.txt"

# 2.2 记录核心中间件与系统版本
{
  echo "=== OS & Kernel ==="
  cat /etc/os-release 2>/dev/null
  uname -a
  echo "=== MariaDB ==="
  /opt/xbrother/bin/mysql -h 172.28.51.197 -P 4006 -u gj -p"${MYSQL_PASS}" -e "SELECT VERSION(), @@character_set_database, @@collation_database;"
  echo "=== ClickHouse ==="
  /opt/xbrother/bin/clickhouse-client -h 172.28.51.197 --port 9000 -u gj --password="${CH_PASS}" -q "SELECT version()"
  echo "=== NATS ==="
  nats-server -v 2>/dev/null || curl -s http://127.0.0.1:8422/varz | head -c 400
  echo ""
  echo "=== Monit Summary (196) ==="
  monit summary 2>/dev/null || true
} > "${EXPORT_DIR}/versions/middleware_and_env.txt"

# 2.3 提取 /opt/data/xrocket/package/ 目录树及小体积整包清单文件（严禁拷大包！）
find /opt/data/xrocket/package -maxdepth 3 -ls > "${EXPORT_DIR}/versions/package_dir_tree.txt" 2>/dev/null || true
find /opt/data/xrocket/package -maxdepth 3 -type f \( -name "*.yaml" -o -name "*.yml" -o -name "*.json" \) -size -5M \
  -exec cp --parents {} "${EXPORT_DIR}/versions/xrocket_manifests/" \; 2>/dev/null || true
# 对提取的清单文件中可能出现的密码/密钥字段做脱敏处理
```

---

### 步骤 3：导出 MariaDB 4 个核心业务库 + `dboperator` 迁移水位

```bash
# 3.1 导出 4 个核心升级业务库（xtwin / xtwin_expr / xtwin_insight / xhouse）
for db in xtwin xtwin_expr xtwin_insight xhouse; do
  /opt/xbrother/bin/mysqldump -h 172.28.51.197 -P 4006 -u gj -p"${MYSQL_PASS}" \
    --single-transaction --quick --routines --triggers --hex-blob --databases "$db" \
    | gzip > "${EXPORT_DIR}/mysql/${db}.sql.gz"
done

# 3.2 检查 xtwin_builder 库大小：若总大小 < 200 MB，一并导出（便于测试环境对齐 builder 组态/模板元数据）
/opt/xbrother/bin/mysql -h 172.28.51.197 -P 4006 -u gj -p"${MYSQL_PASS}" -e \
  "SELECT table_schema, ROUND(SUM(data_length+index_length)/1024/1024, 2) AS size_mb
   FROM information_schema.tables
   WHERE table_schema IN ('xtwin','xtwin_expr','xtwin_insight','xhouse','xtwin_builder','dboperator')
   GROUP BY table_schema;" > "${EXPORT_DIR}/mysql/db_sizes.txt"
# 若 xtwin_builder < 200 MB 则执行：
# /opt/xbrother/bin/mysqldump -h 172.28.51.197 -P 4006 -u gj -p"${MYSQL_PASS}" \
#   --single-transaction --quick --routines --triggers --hex-blob --databases xtwin_builder \
#   | gzip > "${EXPORT_DIR}/mysql/xtwin_builder.sql.gz"

# 3.3 导出 dboperator.migration_record（仅导出水位数据，供测试机按需同步目标服务记录，切勿整库覆盖测试机 dboperator）
/opt/xbrother/bin/mysql -h 172.28.51.197 -P 4006 -u gj -p"${MYSQL_PASS}" -e \
  "SHOW CREATE TABLE dboperator.migration_record\G SELECT * FROM dboperator.migration_record;" \
  > "${EXPORT_DIR}/mysql/dboperator_migration_record.txt"
/opt/xbrother/bin/mysqldump -h 172.28.51.197 -P 4006 -u gj -p"${MYSQL_PASS}" \
  --single-transaction --no-create-info --replace dboperator migration_record \
  > "${EXPORT_DIR}/mysql/dboperator_migration_record_all.sql"

# 注意：xhouse.sql.gz 中 buckets/78739a75aa6f539db8f8b52fa7dd35b5 的 JSON 内含现场 ClickHouse 密码，
# 请在打包交付前说明或对该单行密码脱敏替换（保留 buckets/78739a75aa6f539db8f8b52fa7dd35b5 这一行本身，
# 以便测试环境复现“升级前删除旧冲突桶”的步骤）。
```

---

### 步骤 4：导出 ClickHouse DDL 与安全抽样时序数据

#### 4.1 导出 `metrics` 与 `usage_points` 全表 DDL（必须）

```bash
/opt/xbrother/bin/clickhouse-client -h 172.28.51.197 --port 9000 -u gj --password="${CH_PASS}" -q \
  "SHOW DATABASES" > "${EXPORT_DIR}/clickhouse/databases.txt"

for db in metrics usage_points; do
  {
    echo "CREATE DATABASE IF NOT EXISTS ${db};"
    /opt/xbrother/bin/clickhouse-client -h 172.28.51.197 --port 9000 -u gj --password="${CH_PASS}" -q \
      "SELECT concat(create_table_query, ';')
       FROM system.tables
       WHERE database = '${db}'
       ORDER BY engine = 'MaterializedView', name"
  } > "${EXPORT_DIR}/clickhouse/${db}_ddl.sql"
done
```

#### 4.2 先预估 `metrics.samples` 体量，再按阈值选择抽样方案（严禁盲导全量！）

```bash
# 先评估最近 3 天全量行数与压缩估算大小（带严格内存/线程限制）
/opt/xbrother/bin/clickhouse-client -h 172.28.51.197 --port 9000 -u gj --password="${CH_PASS}" -q \
  "SELECT
     count() AS rows_3d,
     min(__ts__) AS min_ts,
     max(__ts__) AS max_ts,
     uniq(__name__) AS series_cnt
   FROM metrics.samples
   WHERE __ts__ >= now() - INTERVAL 3 DAY
   SETTINGS max_threads = 2, max_memory_usage = 2000000000" \
  > "${EXPORT_DIR}/clickhouse/samples_3d_stats.txt"
cat "${EXPORT_DIR}/clickhouse/samples_3d_stats.txt"
```

**抽样决策规则（先做精准能源抽样，再视体量决定是否加导最近 3 天全量）**：

1. **必导包（精准能源 7 天抽样，体积小、100% 覆盖能源计费/聚合/重算）**：
   - 从 MariaDB `xtwin.vertex` 取出所有 `ACElectricityMeter`、`MultiElectricityMeter`（以及其他电表/水表模型）的 `name`，合并 `xtwin_insight.measurements`、`billings`、`quota_limits` 中涉及的全部设备/对象 ID（如 `0_2157`、`0_2159`、`0_2160`、`0_2164`、`0_2166`、`0_2273`、`0_1256`、`0_1780`、`0_969` 等）；
   - 生成唯一 ID 清单 `energy_twin_ids.txt`，构造 SQL 文件按 `splitByChar('_', __name__)` 前两段匹配导出最近 **7 天** `metrics.samples` 为 `clickhouse/metrics_samples_energy_7d.native.gz`（全程带 `SETTINGS max_threads = 2, max_memory_usage = 2000000000`）。

   ```bash
   # 生成能源相关对象 ID 清单（去重）
   /opt/xbrother/bin/mysql -h 172.28.51.197 -P 4006 -u gj -p"${MYSQL_PASS}" -N -e "
     SELECT DISTINCT name FROM xtwin.vertex
     WHERE deleteTime = 0
       AND (model LIKE '%Meter%' OR model LIKE '%Branch%' OR model LIKE '%Power%')
     UNION
     SELECT DISTINCT SUBSTRING_INDEX(kvs_key, ':', 1) FROM xtwin_insight.measurements
     UNION
     SELECT DISTINCT SUBSTRING_INDEX(kvs_key, ':', 1) FROM xtwin_insight.billings
     UNION
     SELECT DISTINCT SUBSTRING_INDEX(kvs_key, ':', 1) FROM xtwin_insight.quota_limits;
   " | grep -E '^[0-9]+_[0-9]+$' | sort -u > "${EXPORT_DIR}/clickhouse/energy_twin_ids.txt"

   # 用 python 生成精确 SQL 文件（避免命令行参数过长），导出最近 7 天 Native 格式
   python3 -c '
   ids = [l.strip() for l in open("/opt/data/export_humeng_mock/clickhouse/energy_twin_ids.txt") if l.strip()]
   in_list = ",".join(f"\x27{i}\x27" for i in ids)
   sql = f"""SELECT * FROM metrics.samples
   WHERE __ts__ >= now() - INTERVAL 7 DAY
     AND concat(splitByChar(\x27_\x27, __name__)[1], \x27_\x27, splitByChar(\x27_\x27, __name__)[2]) IN ({in_list})
   FORMAT Native
   SETTINGS max_threads = 2, max_memory_usage = 2000000000"""
   open("/opt/data/export_humeng_mock/clickhouse/export_energy_7d.sql", "w").write(sql)
   '

   /opt/xbrother/bin/clickhouse-client -h 172.28.51.197 --port 9000 -u gj --password="${CH_PASS}" \
     --queries-file "${EXPORT_DIR}/clickhouse/export_energy_7d.sql" \
     | gzip > "${EXPORT_DIR}/clickhouse/metrics_samples_energy_7d.native.gz"
   ```

2. **可选增强包（全量最近 1~3 天抽样，用于回归 `xtwin-expr` 897 条非能源表达式）**：
   - 查看 `samples_3d_stats.txt`：
     - 若 `rows_3d <= 20,000,000`（约 2 千万行以内），可再导出一份最近 **2 天**全量样本 `metrics_samples_all_2d.native.gz`（压缩后通常 < 1 GB）；
     - 若 `rows_3d > 20,000,000`，则改导最近 **6~12 小时**全量样本 `metrics_samples_all_12h.native.gz`，确保单个压缩包不超过 **1 GB**、不给生产磁盘/内存带来压力。

---

### 步骤 5：顺手完成升级前最后 3 项只读补查（一趟办完！）

```bash
# 5.1 确认 MultiElectricityMeter（如 0_1108/0_1109/0_1110）与 ACElectricityMeter 实采测点号
# （用于敲定迁移 SQL 中 MultiElectricityMeter 用 1_24_0 还是 1_1106_0，以及瞬时功率测点号）
/opt/xbrother/bin/mysql -h 172.28.51.197 -P 4006 -u gj -p"${MYSQL_PASS}" -e "
  SELECT model, GROUP_CONCAT(name LIMIT 5) AS sample_ids
  FROM (SELECT model, name FROM xtwin.vertex WHERE deleteTime=0 AND model IN ('dtdl:asset:ACElectricityMeter','dtdl:asset:MultiElectricityMeter') ORDER BY name) t
  GROUP BY model;" > "${EXPORT_DIR}/checks/meter_samples.txt"

/opt/xbrother/bin/clickhouse-client -h 172.28.51.197 --port 9000 -u gj --password="${CH_PASS}" -q "
  SELECT DISTINCT __name__
  FROM metrics.samples
  WHERE __ts__ >= now() - INTERVAL 1 DAY
    AND (__name__ LIKE '0_1108_%' OR __name__ LIKE '0_1109_%' OR __name__ LIKE '0_1110_%')
  ORDER BY __name__
  LIMIT 100
  SETTINGS max_threads = 2, max_memory_usage = 2000000000" \
  > "${EXPORT_DIR}/checks/multi_meter_telemetries.txt"
# 请同时从 meter_samples.txt 中任取 3 个 ACElectricityMeter ID，用同样方式查询近 1 天 DISTINCT __name__ 存入 ace_meter_telemetries.txt！

# 5.2 确认 xtwin.edge 中 measures 边 & saving_baselines / billing_lro 是否含旧 UUID
/opt/xbrother/bin/mysql -h 172.28.51.197 -P 4006 -u gj -p"${MYSQL_PASS}" -e "
  SELECT 'xtwin.edge(measures)' AS item, COUNT(*) AS cnt FROM xtwin.edge WHERE deleteTime = 0 AND kindName = 'measures'
  UNION ALL
  SELECT 'saving_baselines(uuid)', COUNT(*) FROM xtwin_insight.saving_baselines
    WHERE CAST(kvs_value AS CHAR) LIKE '%6fba549c-1c1d-46f6-9004-1d170569b3c7%'
       OR CAST(kvs_value AS CHAR) LIKE '%51d4b88f-0e44-4e44-b594-8b8ae81feda6%'
  UNION ALL
  SELECT 'billing_lro(uuid)', COUNT(*) FROM xtwin_insight.billing_lro
    WHERE CAST(kvs_value AS CHAR) LIKE '%6fba549c-1c1d-46f6-9004-1d170569b3c7%'
       OR CAST(kvs_value AS CHAR) LIKE '%51d4b88f-0e44-4e44-b594-8b8ae81feda6%';
  SELECT id, sourceTwinId, targetTwinId, properties FROM xtwin.edge WHERE deleteTime = 0 AND kindName = 'measures' LIMIT 20;
" > "${EXPORT_DIR}/checks/uuid_and_measures_check.txt"

# 5.3 检查旧 xclickhouse_relay 队列目录体积（仅查看，不拷贝）
ls -lh /opt/data/clickhouse-relay/ > "${EXPORT_DIR}/checks/relay_queue_status.txt" 2>&1 || true

# 5.4 如可访问 master 节点 172.28.51.195，顺手检查其内存与 4 服务 RSS（无权限则注明）
# ssh 172.28.51.195 "free -h; ps -eo pid,rss,vsz,comm,args | grep -E 'xtwin|xhouse' | grep -v grep" > "${EXPORT_DIR}/checks/master_195_mem.txt"
```

---

### 步骤 6：采集脱敏配置文件、生成清单并打包校验

1. 拷贝本机可读的核心配置文件到 `${EXPORT_DIR}/configs/`（`xtwin.json`、`xtwin-expr.json`、`xtwin-insight.json`、`xhouse.json`、`relay.toml`、`nodes.yaml`），**务必执行脱敏**将所有密码、DSN 口令、Secret 替换为 `<REDACTED>`。
2. 生成校验和与最终压缩包：
   ```bash
   cd "${EXPORT_DIR}"
   find . -type f ! -name "SHA256SUMS.txt" -exec sha256sum {} + | sort -k2 > SHA256SUMS.txt

   BUNDLE="/opt/data/humeng_mock_bundle_$(date +%Y%m%d).tar.gz"
   tar -czf "${BUNDLE}" -C /opt/data export_humeng_mock
   ls -lh "${BUNDLE}"
   sha256sum "${BUNDLE}"
   ```
3. 编写一份简明报告 `EXPORT_MANIFEST.md`（可随包保存并单独发回给内网 Agent），内容包含：
   - 最终压缩包路径、大小与 SHA256（方便运维拷贝回内网测试环境）；
   - `versions/module_symlinks.txt` 完整模块版本列表及识别出的整包基线版本号（如有）；
   - MariaDB 各库导出大小与行数；
   - ClickHouse 抽样策略、时间区间、行数及压缩包大小；
   - 步骤 5 的 3 项补查结果（**重点给出 `MultiElectricityMeter` 与 `ACElectricityMeter` 实采累计/瞬时测点号**、`measures` 边数量、`195` 内存结果）。

> **收尾提醒**：压缩包被运维拷出后，可通知现场删除 `/opt/data/export_humeng_mock` 与 `/opt/data/humeng_mock_bundle_*.tar.gz` 释放空间。

---

## 四、附：测试 Mock 环境还原速查（交付测试同学直接用）

拿到 `humeng_mock_bundle_YYYYMMDD.tar.gz` 后，测试环境按以下 5 步还原即可开始演练升级：

1. **搭基线环境**：参照 `versions/module_symlinks.txt` 与整包清单，部署与现场一致的旧基线（双节点 ClickHouse `23.12.1.9` + `xclickhouse_relay 1.2.7` + MariaDB `11.4.2` + NATS `2.12.7` + `xrocket.v2 3.4.64` + `xtwin 1.2.52` / `xtwin-expr 1.0.64` / `xtwin-insight 1.1.237` / `xhouse 1.20.72` + 旧前端）。
2. **还原 MariaDB**：停测试机目标 4 服务，导入 `mysql/{xtwin,xtwin_expr,xtwin_insight,xhouse}.sql.gz`（及可选 `xtwin_builder.sql.gz`）；对照 `dboperator_migration_record.txt` **仅更新**测试机 `dboperator.migration_record` 中 `xtwin`/`xtwin_expr`/`xtwin_insight` 的版本水位（不整库覆盖）；保留 `xhouse.buckets` 中旧桶 `buckets/78739a75aa6f539db8f8b52fa7dd35b5` 以复现前置清理步骤。
3. **还原 ClickHouse**：在测试主备两台 ClickHouse 均导入 `clickhouse/metrics_ddl.sql` 与 `clickhouse/usage_points_ddl.sql`（**保持 `usage_points` 为旧 `CollapsingMergeTree`、`derived` 不存在**），并将 `metrics_samples_*.native.gz` 解压导入主备两台 `metrics.samples`（若导出已隔多天，可按需对 `__ts__`/`__tms__`/`__dts__` 做时间平移至近期）。
4. **旧基线自检**：启动旧版 4 服务，确认 1.8 万资产、897 条表达式、2 条 UUID 能源类型、7 条计量、151 条账单及 `metrics.samples` 查询全部正常。
5. **按《互盟项目能效升级评审方案.md》全流程演练**：完整跑通“冷备 → 升 `xrocket.v2` → 停服执行前置迁移 SQL → 升双节点 `xclickhouse_relay 1.3.28` → 按序升 `xtwin`/`xtwin-expr`/`xtwin-insight`/`xhouse`/前端 → 双写 T1~T6 验收 → 秒级降级与完整回滚演练”。

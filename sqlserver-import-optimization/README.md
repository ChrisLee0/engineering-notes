# 1,200 万行全量导入优化复盘

[English version](README.en.md)

**全量导入 1,200 万行，DEV 从 6 小时缩短到 2 小时，配置了从库的 PROD 从 16 小时缩短到 4 小时。原先耗时约 1 分钟的查询降到 1 秒以内。** 这套业务每周全量刷新两次，导入完成后主要供查询使用。写入集中在导入窗口，读取集中在已发布的数据上，因此可以分别设计接收数据、构建查询表和发布新版本的方式。

下图给出同类项目可以复用的结构。文中的表名和列名均为示例。文末汇总整套流程的实测结果，单项技术的贡献没有单独计时。

```mermaid
flowchart TD
    A["Excel 分批读取"] --> B["Java 拆行与规则计算"]
    B --> C["JDBC 批量写入暂存表 Stage"]
    C --> D["库内复制到备用表 MainNext"]
    C --> H["History 留存审计数据"]
    D --> V["建立查询索引并校验行数与业务汇总"]
    V --> S["短事务切换正式表 Main"]
    S --> Q["业务查询与分组统计"]
```

## 1. Java 到 SQL Server：让 JDBC 批处理走 Bulk Copy

一次读取 5,000 行 Excel，经过拆行可能产生 5,000～6,500 多行数据库记录。这里有三个不同的批量边界，调优时要能从日志中分辨它们。

| 边界 | 本例做法 | 影响 |
| --- | --- | --- |
| Excel 读取批次 | 每次读取约 5,000 行源数据 | 限制内存峰值；校验应保留拆行后的预期行数 |
| JDBC 执行批次 | MyBatis 使用 `ExecutorType.BATCH`，约每 1,000 条目标记录调用 `flushStatements()`，末尾再 flush | 相同形状的参数化 INSERT 可交给驱动批量发送 |
| 数据库事务 | 由 Spring 事务边界决定提交时点 | 一次事务可包含多次 flush；提交频率影响日志等待、回滚成本和重跑粒度 |

Microsoft JDBC Driver 9.2 起支持把符合条件的 `executeBatch()` 转成 Bulk Copy。Mapper 保持固定列清单，让每行复用同一条预编译语句。例如 `INSERT INTO dbo.Stage (recordId, fixBucket) VALUES (?, ?)`，在 MyBatis 中用 `#{recordId}` 和 `#{fixBucket}` 绑定参数。不同列组合的动态 SQL 会拆散批次。用 `<foreach>` 拼成一条多行 VALUES 的 SQL，也不能据此判断驱动走了 Bulk Copy。

### 在 Liberty 的 JNDI 数据源中开启

先找到业务实际 lookup 的 JNDI 名称，在对应的 `server.xml` 数据源中，把 `useBulkCopyForBatchInsert=true` 追加到 Microsoft JDBC URL。下面展示一个已有容器认证别名和驱动库的例子。实际修改只需合并 URL 参数，沿用原有的认证、TLS、连接池、事务类型和驱动引用。

```xml
<dataSource id="ImportDS" jndiName="jdbc/ImportDS"
            containerAuthDataRef="existingDbAuth">
    <jdbcDriver libraryRef="existingMssqlDriver"/>
    <properties.microsoft.sqlserver
        URL="jdbc:sqlserver://db.example.internal:1433;databaseName=ImportDb;encrypt=true;useBulkCopyForBatchInsert=true"/>
</dataSource>
```

1. 核对 Liberty 驱动库实际加载的 Microsoft JDBC JAR。对现有的 Java 8 环境选兼容的 jre8 构建。通过 JNDI 连接的 `getMetaData().getDriverVersion()` 查看运行时版本，独立诊断时用 try-with-resources 归还连接。
2. 配置生效后用新建的物理连接运行原 Mapper。能 unwrap 成 `SQLServerConnection` 时，可读 `getUseBulkCopyForBatchInsert()` 看开关；Liberty 包装连接或驱动类加载器不同，都可能影响 unwrap。连接 URL 或开关值只能说明配置，无法证明某条 SQL 命中。
3. 在 DEV 给 `SQLServerBulkCopy.writeToServer()` 加断点，从真实 MyBatis 导入入口执行一批，确认调用栈来自驱动的批处理。这次调试已经观察到该方法被调用。换到 Liberty 后应在对应实例复验。用包含 NULL、默认值、约束和触发器的样本对比普通批处理结果，再测吞吐量。

[Microsoft JDBC 批插入的适用条件与限制](https://learn.microsoft.com/en-us/sql/connect/jdbc/use-bulk-copy-api-batch-insert-operation) · [Open Liberty 数据源配置，参见 properties.microsoft.sqlserver 的 URL 属性](https://openliberty.io/docs/latest/reference/config/dataSource.html)

## 2. 有从库时，怎样减少或避开同步提交等待？

PROD 配有从库，全量导入耗时从 16 小时降到 4 小时，每次节省 12 小时。只知道有从库，还不能把比 DEV 多出的 2 小时全部归给同步。先确认部署是 Always On 可用性组（AG）、事务复制，还是其他方案。下面的同步确认机制针对 **同步提交的 AG**。

```mermaid
sequenceDiagram
    participant A as 应用
    participant P as 主副本
    participant S as 同步辅助副本
    A->>P: 提交完全持久事务
    par 本地日志持久化
        P->>P: 写入事务日志
    and 远端日志持久化
        P->>S: 发送日志块
        S->>S: 写入事务日志
        S-->>P: 确认日志已落盘
    end
    P-->>A: 提交完成
    Note over S: 日志重做可继续进行
```

**先定位谁在等。** 在导入连接上记录 `@@SPID`。由具备相应权限的监控连接在导入期间执行下列查询，把会话 ID 替换为实际值；任务开始和结束各取一次累计值并计算差额，连接池中要确认两次是同一会话。并行使用多个连接时分别采样。重点看 `HADR_SYNC_COMMIT`（等待同步副本确认）和 `WRITELOG`（等待日志刷盘），同时记录提交次数及各导入阶段的墙钟时间。多个会话的等待可以重叠。

```sql
DECLARE @ImportSessionId int = 57;
SELECT wait_type, waiting_tasks_count, wait_time_ms
FROM sys.dm_exec_session_wait_stats
WHERE session_id = @ImportSessionId
  AND wait_type IN ('HADR_SYNC_COMMIT', 'WRITELOG');

SELECT name, delayed_durability_desc
FROM sys.databases
WHERE database_id = DB_ID();
```

| 可选做法 | 能避开什么等待 | 条件与代价 |
| --- | --- | --- |
| 合并小事务，继续同步提交 | 减少应用反复提交并等待确认的次数 | 保留原持久性承诺。分批压测日志增长和失败重跑耗时；已有一个大事务时，减少 MyBatis flush 次数不会减少 COMMIT 次数 |
| 对可从源文件重建的事务使用延迟持久化 | 符合条件的提交可在本地刷盘和同步副本确认前返回 | 数据库为 ALLOWED 时按事务选择；主库故障时，已返回成功的数据也可能丢失。日志仍要传送，持续写入仍可能受日志、网络和副本吞吐限制 |
| 将对应 AG 副本改为异步提交 | 主库无需等待该副本确认；其他同步副本仍可能影响提交 | DBA 按副本评估恢复点目标与故障转移。这个配置影响该副本承载的 AG 数据库，无法只给某张 History 表设置 |
| 把可重建的暂存数据放在 AG 外的独立数据库 | 暂存阶段的本地事务无需等待 AG 确认 | 需要设计故障后重跑；写回 AG 内正式库仍遵循其提交策略。跨库不能直接 SWITCH，先在正式库准备同库备用表 |

此前检查的数据库返回 **DISABLED**。在这个状态下，即使写出下面的 ON，该提交仍然完全持久；因此本次成绩不能归因于开启了延迟持久化。以下仅展示 DBA 已确认 ALLOWED 后，可重建数据在**本地、单库事务**中的提交位置。

```sql
BEGIN TRANSACTION;
-- 在同一连接上写入本批可重建的数据。
COMMIT TRANSACTION WITH (DELAYED_DURABILITY = ON);
```

Spring 或 Liberty/JTA 已管理事务时，事务管理器应拥有最终提交权，在 Mapper 中再执行 COMMIT 可能破坏事务边界。跨库或分布式事务仍然完全持久；启用事务复制或 CDC 的数据库不支持延迟持久化。对于正式发布，保留完全持久提交，并把源文件和可重跑批次留到发布校验完成。

[Always On 提交模式](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/availability-modes-always-on-availability-groups) · [SQL Server 事务持久性与功能限制](https://learn.microsoft.com/en-us/sql/relational-databases/logs/control-transaction-durability)

## 3. 库内复制：让 SQL Server 并行执行 INSERT … SELECT

Stage 已经在 SQL Server 中时，直接在库内投影和复制，省去 Java 将数据读出、序列化、再传回服务器的往返。把表锁提示写在**目标表**上。显式列清单尤其重要：两侧按位置对应，列名相同也不会自动匹配。

```sql
INSERT INTO dbo.MainNext WITH (TABLOCK)
    (recordId, importDate, fixBucket)
SELECT s.recordId, s.importDate, s.fixBucket
FROM dbo.Stage AS s;
```

从 SQL Server 2016、数据库兼容级别 130 起，单条语句可以并行写入 heap（堆表）或无非聚集索引的 CCI。压测时可先用没有额外索引的备用表。目标若有 IDENTITY 且 `IDENTITY_INSERT` 为 OFF，会限制这种并行插入。本例的 recordId 来自 Stage，备用表可以用普通列承接，再按正式表的设计建立对应索引。

**怎么判断并行是否发生？** 打开实际执行计划，检查目标 Insert 算子各工作线程的实际写入行数。如果只有源表扫描用了多个线程，目标写入仍可能串行。用同一份 Stage 分别测试加和不加 TABLOCK，记录复制加建索引的总耗时、CPU 和日志增长。TABLOCK 提供并行机会，优化器仍可能选择串行计划。

这里的“并行”指一个执行计划中的多个工作线程。`INSERT … SELECT WITH (TABLOCK)` 会持有目标表排他锁，多开几个 Java 连接写同一个目标通常只会互相等待。目标选备用表，线上读取才能继续访问 Main。最小日志另有恢复模式和目标表等前提，不能从 TABLOCK 推断日志量。

[Microsoft INSERT 文档，参见 Parallelism 与 Logging Behavior](https://learn.microsoft.com/en-us/sql/t-sql/statements/insert-transact-sql)

## 4. CCI 为什么适合这张主表？

以 `GROUP BY fixBucket`、`MIN(recordId)` 为例。一行有约 45 列，这条统计只需要其中两列。行存全表扫描会读取包含其他列的数据页；聚集列存索引（Clustered Columnstore Index，CCI）将主表按行组组织，再把每个行组中的各列分别压缩成列段。扫描只需取相关列；若过滤条件与列段的值域匹配，还可能跳过整段。执行计划使用批模式时，一次可处理一批值。

| 访问方式 | 设计选择 | 本例中的理由 |
| --- | --- | --- |
| 全量刷新、扫描大量数据、按少数几列聚合 | 主表采用 CCI | 降低扫描字节数，也减少宽表读取无关列的成本 |
| 按 recordId 精确定位，或按顺序取下一页 20 行 | 根据实际计划补窄的非聚集 B-tree 索引 | CCI 不会自动为每列建立可点查的有序索引 |
| 接收大量小批写入、随后一次转换 | 对比 Stage 用 heap、MainNext 用 CCI 的总耗时 | heap 接收简单；CCI 的压缩、索引构建可移到发布前 |
| 高频单行更新 | 单独评估行存 | 在压缩行组中更新可能产生删除标记并写入增量存储，读写模式与本例不同 |

之前主表使用聚集行存主键，加上仅覆盖两列的非聚集列存索引（NCCI）。NCCI 在行存之外保留所选列的列存副本；改为 CCI 后，主表本身使用列存。此次记录的主表空间约从 **27 GB 降到 1.45 GB**，减少约 95%。这个数字比较的是两种整表物理设计，包含原有索引的影响。

```sql
-- 示例：在准备好的备用 heap 上建立 CCI，再运行代表性查询。
CREATE CLUSTERED COLUMNSTORE INDEX CCI_MainNext ON dbo.MainNext;

SELECT fixBucket, MIN(recordId) AS firstRecordId
FROM dbo.MainNext
GROUP BY fixBucket;
```

记录相同参数、行数和缓存条件下的执行计划、逻辑读和耗时。已有聚集主键的表需要先处理聚集索引冲突；如果业务依赖唯一性，可在新设计中用唯一非聚集索引保留约束。批量装载与逐行点查的索引需求不同，建索引的成本也要计入导入时间。

[SQL Server 列存查询性能](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-query-performance) · [列存装载指南](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-data-loading-guidance)

## 5. 备用表发布：用两次 SWITCH 缩短线上切换窗口

正式表 Main 在导入期间继续提供上一版数据。发布前，完成 MainNext 的装载、索引构建和校验，包括拆行后的总行数、recordId 唯一性及关键分组计数。预留空表 MainOld 接收旧版本。

| 时点 | Main（应用始终读这里） | MainNext | MainOld |
| --- | --- | --- | --- |
| 发布前 | 旧版 | 已校验的新版 | 空 |
| 事务内第一次 SWITCH 后 | 空 | 新版 | 旧版 |
| 第二次 SWITCH 并提交后 | 新版 | 空 | 旧版 |

```sql
SET XACT_ABORT ON;
BEGIN TRY
    BEGIN TRANSACTION;
    ALTER TABLE dbo.Main SWITCH TO dbo.MainOld;
    ALTER TABLE dbo.MainNext SWITCH TO dbo.Main;
    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF XACT_STATE() <> 0 ROLLBACK TRANSACTION;
    THROW;
END CATCH;
```

SWITCH 更改已分配数据的归属，发布时不用重新复制 1,200 万行。两次切换在同一事务内，业务不会读到已提交的中间空表。两端都需要 Sch-M 锁，长查询可能让切换等锁，因此应把建索引和全量校验放在事务外。

整表切换示例要求同库、目标为空，对应表及索引位于匹配的文件组。用同一份 DDL 维护三张表，核对列顺序、类型、可空性、CCI、其他索引与约束，另查外键等 SWITCH 限制。只有 DML 权限的导入账号需要通过有相应 ALTER 权限的发布过程或 DBA 执行。切换失败时事务回滚；提交后若校验发现问题，只读业务可在另一短事务里先把 Main 切回空的 MainNext，再把 MainOld 切回 Main。确认新版后再按留存策略腾空 MainOld，供下一次发布使用。

[Microsoft ALTER TABLE 文档，参见 SWITCH 与锁行为](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql)

## 成果与复测口径

| 实测项目 | 优化前 | 优化后 | 可报告的结果 |
| --- | ---: | ---: | --- |
| DEV 导入 1,200 万行 | 6 小时 | 2 小时 | 每次节省 4 小时，耗时减少约 67%；整批平均吞吐从 200 万行/小时升至 600 万行/小时 |
| PROD 导入 1,200 万行，有从库 | 16 小时 | 4 小时 | 每次节省 12 小时，耗时减少 75%。整批平均吞吐从 75 万行/小时升至 300 万行/小时 |
| 原先最慢的查询 | 约 1 分钟 | 小于 1 秒 | 同一查询从分钟级降到亚秒级 |

这次最值得复用的做法，是给每一段工作留下单独的计时点：源文件解析、JDBC 发送与提交、库内复制、建索引、等锁及切换。导入侧用校验后的目标行数计算吞吐，查询侧保存代表性 SQL 的执行计划。这样下次面对“生产比开发多花两小时”，就能定位时间花在哪一段，再决定该调驱动、改表结构，还是排查副本确认。

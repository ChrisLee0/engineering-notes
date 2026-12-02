# Tuning a 12-million-row SQL Server refresh

[中文版](README.md)

A full refresh of 12 million rows fell from six hours to two in DEV and from 16 hours to four in PROD, where a secondary database was in place. The query that previously took about a minute finished in under a second.

The workload has two distinct phases. Twice a week, a Java application reads Excel files and rebuilds the dataset. Between refreshes, the live table primarily serves queries. That gave us room to load and validate the next version while colleagues continued using the current one.

The diagram shows the refresh pattern. Table and column names are illustrative. The timings at the end cover the whole job. We did not benchmark each change in isolation.

```mermaid
flowchart TD
    A["Read Excel in chunks"] --> B["Expand rows and apply rules in Java"]
    B --> C["Batch rows into Stage over JDBC"]
    C --> H["Copy audit data to History"]
    C --> D["Copy rows into MainNext"]
    D --> V["Build indexes and validate totals"]
    V --> S["Switch the new data into Main"]
    S --> Q["Serve queries and aggregations"]
```

## 1. Use JDBC Bulk Copy for the Java-to-SQL Server load

One chunk of 5,000 Excel rows can expand to 6,500 or more database rows. Three boundaries matter when tuning that path.

| Boundary | How the import uses it | What it controls |
| --- | --- | --- |
| Excel read | Read about 5,000 source rows at a time | Peak application memory. Track the expected row count after expansion for validation. |
| JDBC batch | Use MyBatis `ExecutorType.BATCH`, call `flushStatements()` about every 1,000 output rows and flush the final partial batch | How many parameter sets the driver can send together for a given SQL statement |
| Database transaction | Spring defines when the transaction commits | One commit can cover several flushes. The boundary determines how often the application waits for commit and how much work a retry must repeat. |

Microsoft JDBC Driver 9.2 and later can use its Bulk Copy API for eligible calls to `executeBatch()`. Give the MyBatis mapper a fixed column list so rows reuse the same prepared statement, such as `INSERT INTO dbo.Stage (recordId, fixBucket) VALUES (?, ?)`. Bind the parameters with `#{recordId}` and `#{fixBucket}`. Dynamic column lists can split a batch. A MyBatis `<foreach>` that constructs a single multi-row VALUES statement takes a different execution path.

### Enable and verify Bulk Copy in Liberty

Find the JNDI name the application actually looks up. In the corresponding data source in `server.xml`, append `useBulkCopyForBatchInsert=true` to the Microsoft JDBC URL. The example assumes an existing authentication alias and driver library. Merge the property into the deployed URL so the application retains its authentication, TLS, pooling and transaction settings.

```xml
<dataSource id="ImportDS" jndiName="jdbc/ImportDS"
            containerAuthDataRef="existingDbAuth">
    <jdbcDriver libraryRef="existingMssqlDriver"/>
    <properties.microsoft.sqlserver
        URL="jdbc:sqlserver://db.example.internal:1433;databaseName=ImportDb;encrypt=true;useBulkCopyForBatchInsert=true"/>
</dataSource>
```

1. Check which Microsoft JDBC JAR Liberty actually loads. For Java 8, use a compatible jre8 build. Call `getMetaData().getDriverVersion()` on a JNDI connection to confirm the runtime version. Use try-with-resources to return a connection acquired for a standalone diagnostic.
2. After the configuration takes effect, run the existing mapper on a fresh physical connection. If the Liberty connection can unwrap to `SQLServerConnection`, inspect `getUseBulkCopyForBatchInsert()`. Connection wrappers and separate driver class loaders can interfere with unwrapping. The flag verifies the setting. The next step verifies the execution path.
3. In DEV, set a breakpoint in `SQLServerBulkCopy.writeToServer()` and run one batch through the real import entry point. Check that the driver’s batch execution appears in the call stack. We observed this method during debugging. Repeat the check on the target Liberty instance, then compare the loaded rows with ordinary batching on a sample that exercises NULLs, defaults, constraints and triggers before timing throughput.

[Microsoft JDBC batch insert and Bulk Copy](https://learn.microsoft.com/en-us/sql/connect/jdbc/use-bulk-copy-api-batch-insert-operation) · [Open Liberty data source configuration](https://openliberty.io/docs/latest/reference/config/dataSource.html)

## 2. Measure what the import waits for when a secondary is present

With a secondary in place, the production refresh fell from 16 hours to four, saving 12 hours per run. The two-hour gap against DEV does not tell us how much time replication added. First identify the topology. An Always On availability group (AG) and transactional replication have different commit paths. The diagram shows a fully durable transaction with a participating synchronous-commit AG secondary.

```mermaid
sequenceDiagram
    participant A as Application
    participant P as Primary
    participant S as Synchronous secondary
    A->>P: Commit transaction
    par Local log flush
        P->>P: Harden log locally
    and Remote log flush
        P->>S: Send log blocks
        S->>S: Harden log locally
        S-->>P: Acknowledge hardening
    end
    P-->>A: Return commit success
    Note over S: Redo can continue after acknowledgment
```

Capture `@@SPID` on the import connection. From a monitoring connection with sufficient permissions, substitute that session ID below. Sample cumulative waits at the start and end of the run, before the session closes, and calculate the difference. With pooling, verify that both samples refer to the same physical session. If several connections perform the import, collect each separately.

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

`HADR_SYNC_COMMIT` measures time waiting for a synchronous secondary to acknowledge log hardening. `WRITELOG` measures waits for a log flush. Record commit counts and elapsed time per phase alongside these waits. Waits on different sessions can overlap.

| Option | Effect on the commit path | Trade-off |
| --- | --- | --- |
| Group small transactions into larger commits | Fewer synchronous acknowledgments on the application's critical path | Preserves the durability guarantee. Measure log growth and retry cost. If one transaction already covers the whole batch, reducing MyBatis flushes leaves the commit count unchanged. |
| Use delayed durability for work recoverable from the source file | An eligible commit can return before local log hardening and secondary acknowledgment | With database setting ALLOWED, each transaction can opt in. A crash can lose acknowledged work. Log transport continues and may still limit sustained throughput. |
| Configure a secondary for asynchronous commit | The primary can commit without waiting for that secondary | Other synchronous secondaries may still affect commit latency. The DBA must assess recovery point and failover requirements. The setting applies at replica scope across the AG databases. |
| Stage rebuildable data in a separate database outside the AG | Local staging transactions avoid the AG acknowledgment | Provide a restart path. Final writes into the AG database follow its commit policy. A table switch requires both tables in the same database, so build the replacement there before publication. |

The database we checked reported **DISABLED** for delayed durability. At that setting SQL Server honors full durability even when the COMMIT requests ON. The following example shows the commit point for a **local, single-database transaction** after a DBA has confirmed ALLOWED and the batch can safely be replayed.

```sql
BEGIN TRANSACTION;
-- Write the replayable batch on this connection.
COMMIT TRANSACTION WITH (DELAYED_DURABILITY = ON);
```

When Spring or Liberty/JTA manages the transaction, let the transaction manager own the final commit. A COMMIT inside a mapper can break that boundary. Cross-database and distributed transactions retain full durability. Databases with transactional replication or change data capture (CDC) enabled do not support delayed durability. Keep the publication transaction fully durable and retain the source file until the published data passes validation.

[Always On availability modes](https://learn.microsoft.com/en-us/sql/database-engine/availability-groups/windows/availability-modes-always-on-availability-groups) · [SQL Server transaction durability](https://learn.microsoft.com/en-us/sql/relational-databases/logs/control-transaction-durability)

## 3. Copy rows inside SQL Server with INSERT … SELECT and TABLOCK

Once rows are in Stage, SQL Server can copy the required columns directly into MainNext. This saves a round trip through Java and a second serialization of the same rows. Put the lock hint on the **target**. SQL Server maps the SELECT expressions to target columns by position, so list both sides explicitly.

```sql
INSERT INTO dbo.MainNext WITH (TABLOCK)
    (recordId, importDate, fixBucket)
SELECT s.recordId, s.importDate, s.fixBucket
FROM dbo.Stage AS s;
```

Starting with SQL Server 2016 at database compatibility level 130, a single statement can insert rows in parallel into an eligible heap or a clustered columnstore index (CCI) with no nonclustered indexes. For an initial benchmark, use a replacement table with no secondary indexes. An identity column on the target with `IDENTITY_INSERT` set to OFF prevents this parallel insert path. Here Stage supplies recordId, so an ordinary column can hold the value. Build the indexes required by the live schema before the switch.

To verify parallel writes, open the **actual execution plan** and inspect the row counts per worker on the target Insert operator. A parallel source scan can feed a serial insert. Run the same Stage data with and without TABLOCK and compare elapsed time for the copy **plus index creation**, CPU time and log growth. The optimizer can still choose a serial plan.

Parallelism here means workers within one statement. This form of INSERT with TABLOCK takes an exclusive table lock on the target, so separate Java connections trying to insert into it can block each other. Loading MainNext keeps that lock off Main. Minimal logging has separate prerequisites, including the recovery model and target structure.

[Microsoft INSERT reference, including parallelism and logging](https://learn.microsoft.com/en-us/sql/t-sql/statements/insert-transact-sql)

## 4. Choose columnstore for the queries the table actually serves

Consider a query that groups by fixBucket and computes the minimum recordId. The table has around 45 columns, but the query uses only two. A full rowstore table scan reads pages containing the other columns as well. A CCI organizes the table into rowgroups and compresses each column in a rowgroup into its own segment. SQL Server can read the two relevant columns, skip segments whose value ranges rule out a match when a filter applies, and process values in batches when the plan uses batch mode.

| Access pattern | Design to evaluate | Why it fits |
| --- | --- | --- |
| Full refresh followed by large scans and aggregations on a few columns | CCI on the live table | Reduces bytes read during analytical scans |
| Find one recordId or fetch the next 20 rows in order | Add a narrow nonclustered B-tree index if the plan benefits | Provides an ordered access path for selective lookups and paging |
| Frequent small ingestion batches followed by one full build | Heap for Stage, CCI for MainNext | Moves compression and query-index construction into the build before publication |
| Frequent single-row updates | Evaluate rowstore separately | Updates to compressed rowgroups can leave delete markers and add rows to the delta store |

The earlier design had a clustered rowstore primary key and a nonclustered columnstore index (NCCI) covering two columns. The NCCI stored a separate columnar copy of those columns. With a CCI, the base table itself uses columnstore. The measured footprint fell from **27 GB to 1.45 GB**, about a 95% reduction across the two complete physical designs, including the original indexes.

```sql
-- Build the CCI on the prepared heap, then run a representative query.
CREATE CLUSTERED COLUMNSTORE INDEX CCI_MainNext ON dbo.MainNext;

SELECT fixBucket, MIN(recordId) AS firstRecordId
FROM dbo.MainNext
GROUP BY fixBucket;
```

Compare actual plans, logical reads and elapsed time with the same parameters, row counts and cache conditions. If converting a table with an existing clustered primary key, first resolve the competing clustered structures. Preserve required uniqueness with a unique nonclustered index or constraint. Include index build time in the refresh benchmark.

[Columnstore query performance](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-query-performance) · [Columnstore loading guidance](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-data-loading-guidance)

## 5. Publish the replacement table with two SWITCH operations

Readers continue to use Main while MainNext is loading. Before publication, build the matching indexes on MainNext and validate the expected row count after expansion, recordId uniqueness and counts for key business groups. Reserve an empty MainOld table to receive the previous version.

| Point in time | Main, the table readers use | MainNext | MainOld |
| --- | --- | --- | --- |
| Before publication | Previous version | Validated replacement | Empty |
| After the first SWITCH, inside the transaction | Empty | Replacement | Previous version |
| After the second SWITCH and commit | Replacement | Empty | Previous version |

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

SWITCH reassigns existing data allocations, avoiding another physical copy of 12 million rows at publication. Both switches share one transaction, so readers never see a committed intermediate empty table. SQL Server needs schema modification (Sch-M) locks on both sides. A long-running query can delay lock acquisition, which is why index builds and full validation belong outside this short transaction.

For this whole-table switch, use the same database, an empty destination for each switch and matching filegroups for the corresponding tables and indexes. Maintain all three tables from the same DDL. Check column order, types, nullability, indexes, constraints and foreign-key restrictions. An import account with DML-only access needs a deployment procedure with the required ALTER permissions or a DBA to execute the switch.

If either switch fails, the transaction rolls back. If validation finds a problem after commit, this read-only workload also allows a reversal. In another short transaction, switch Main into the now-empty MainNext, then switch MainOld back into Main. Once the replacement has been accepted, clear MainOld according to the retention policy so it can receive the next outgoing version.

[Microsoft ALTER TABLE reference, including SWITCH and locking](https://learn.microsoft.com/en-us/sql/t-sql/statements/alter-table-transact-sql)

## Measured results

| Measurement | Before | After | Outcome |
| --- | ---: | ---: | --- |
| DEV full refresh, 12 million rows | 6 hours | 2 hours | Saved 4 hours per run. Average throughput rose from 2 million to 6 million rows per hour. |
| PROD full refresh, 12 million rows, with a secondary | 16 hours | 4 hours | Saved 12 hours per run, a 75% reduction in elapsed time. Average throughput rose from 750,000 to 3 million rows per hour. |
| Previously slowest query | About 1 minute | Under 1 second | The same query now completes in under a second. |

For the next run, time file parsing, JDBC execution and commits, the in-database copy, index builds, lock acquisition and the switch separately. Calculate throughput from validated output rows and retain the actual plans for representative queries. Those measurements give the team a way to locate the two-hour DEV–PROD gap before changing a driver setting, an index or a replica policy.

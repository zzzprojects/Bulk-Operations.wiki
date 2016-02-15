## Batch
Customize how batch is handled to increase performance.

**Properties:**
- BatchSize
- BatchTimeout
- BatchDelayInterval

```csharp
// Increasing/Decreasing the value affects the performance
// There is no perfect value, it depends on column, trigger, index, etc.
bulk.BatchSize = 100; // Default value = 10,000 for SQL Server

// Specify the timeout for a batch
bulk.BatchTimeout = 180; // seconds, default value = 15s

// Specify the delay between  batch executions
bulk.BatchDelayInterval = 100; // milliseconds, default value = 0
```

## Temporary Table
Customize how and when to use a temporary table instead of inline SQL.

**Properties:**
- TemporaryTableBatchByTable
- TemporaryTableInsertBatchSize
- TemporaryTableMinRecord
- TemporaryTableUseTableLock

```csharp
// Specify how many batch a temporary table must contain
bulk.TemporaryTableBatchByTable = 5; // Default value = 0 (infinite)

// Can increase/decrease performance depending on the number of columns
bulk.TemporaryTableInsertBatchSize = 1000; // Default value = 10,000

// Increasing the value may improve performance for sources with few records
bulk.TemporaryTableMinRecord = 15; // Default value = 10

// Using TableLock may increase performance but also increase row lock
bulk.TemporaryTableUseTableLock = true; // Default value = false
```

## Parallel
Use parallel operation to perform bulk operation in multiple thread. Be careful, threading is often slower then sequential operation.

**Properties:**
- UseParallel
- ParallelBatchByTask
- ParallelMinBatch
- ParallelMinRecord

```csharp
// Specify if parallel execution should be used
bulk.UseParallel = true;

// Parallel use a connection for every task
bulk.ConnectionName = "ConnectionStringName"; 

// Specify the number of batch by parallel task
bulk.ParallelBatchByTask = 5;

// Specify the minimum batch to use parallel
bulk.ParallelMinBatch = 10;

// Specify the minimum number of record to use parallel
bulk.ParallelMinRecord = 100000;
```

## SQL Server Options
Customize how SqlBulkCopy should be used.

```csharp
// SET default options to use when a SqlBulkCopy instance is used
bulk.SqlBulkCopyOptions = SqlBulkCopyOptions.Default | SqlBulkCopyOptions.TableLock;
```

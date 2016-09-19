## What's .NET Bulk Operations?
The library offers high performance operations such as Bulk Insert, Update, Delete and Merge in a database.

**Who Need It?**

Anyone who need to perform an operation in the database on multiple rows fast and efficiently.

```csharp
// Support all type of operations && AutoMapping
var bulk = new BulkOperation(connection);

bulk.BulkInsert(dt);
bulk.BulkUpdate(dt);
bulk.BulkDelete(dt);
bulk.BulkMerge(dt);
```

```csharp
// Support Generic Type && Lambda Expressions
var bulk = new BulkOperation<Customer>(connection);
bulk.ColumnInputExpression = c => new { c.Name,  c.FirstName };
bulk.ColumnOutputExpression = c => c.CustomerID;
bulk.ColumnPrimaryKeyExpression = c => c.Code;
bulk.BulkMerge(customers);
```

## Supported Data Source
- Entity
- DataTable
- DataRow
- DataReader
- Expando Object

```csharp
var bulk = new BulkOperation<Customer>(connection);
bulk.BulkInsert(customers); // Entity
bulk.BulkInsert(dt); // DataTable
bulk.BulkInsert(dr); // DataRow
bulk.BulkInsert(reader); // DataReader
bulk.BulkInsert(expando); // ExpandoObject
```

## Supported Provider
- SQL Server 2008+
- SQL Azure
- SQL Compact
- MySQL
- SQLite
- PostgreSQL
- Oracle

```csharp
// One class for all providers!
var bulk = new BulkOperation(connection);
```
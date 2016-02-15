## BulkInsert&lt;TEntity&gt;
**INSERT** rows in a database table or a view.

```csharp
var bulk= new BulkOperation<Customer>(connection);
bulk.DestinationTableName = "Customer";

// Column Input Expression
bulk.ColumnInputExpression = c => new { c.Code, c.Name };

// Column Output Expression
bulk.ColumnOutputExpression = c => c.CustomerID;

bulk.BulkInsert(customers);
```

## BulkUpdate&lt;TEntity&gt;
**UPDATE** rows in a database table or a view.

```csharp
// Column Primary Key Expression
bulk.ColumnPrimaryKeyExpression = c => c.Code;

bulk.BulkUpdate(customers);
```

## BulkDelete&lt;TEntity&gt;
**DELETE** rows in a database table or a view.

```csharp
bulk.BulkDelete(customers);
```

## BulkMerge&lt;TEntity&gt;
**UPSERT** operation. **INSERT** new rows and **UPDATE** rows matching the primary key in a database table or view.

```csharp
bulk.BulkMerge(customers);
```

## BulkSynchronize&lt;TEntity&gt;
Synchronize a database table or a view with the source. **INSERT** new records, **UPDATE** records matching the primary and **DELETE** records not existing in the source.

```csharp
bulk.BulkSynchronize(customers);
```
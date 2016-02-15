## BulkInsert
**INSERT** rows in a database table or a view.

```csharp
// var bulk = new BulkOperation<TEntity>(connection)
var bulk= new BulkOperation(connection);
bulk.DestinationTableName = "Customer";

// Column Input
bulk.ColumnMappings.Add("Code");
bulk.ColumnMappings.Add("Name");

// Column Output
bulk.ColumnMappings.Add("CustomerID", ColumnMappingDirectionType.Output);

bulk.BulkInsert(dt);
```
## BulkUpdate
**UPDATE** rows in a database table or a view

```csharp
// Column Primary Key
bulk.ColumnMappings.Add("CustomerID", true);

bulk.BulkUpdate(dt);
```

## BulkDelete
**DELETE** rows in a database table or a view.

```csharp
bulk.BulkDelete(dt);
```

## BulkMerge
**UPSERT** operation. **INSERT** new rows and **UPDATE** rows matching the primary key in a database table or view.

```csharp
bulk.BulkMerge(dt);
```

## BulkSaveChanges
**INSERT** added records, **UPDATE** modified records and **DELETE** removed records from a DataTable using the DataRowState value.

```csharp
bulk.BulkSaveChanges(dt);
```

## BulkSynchronize
Synchronize a database table or a view with the source. **INSERT** new records, **UPDATE** records matching the primary key and **DELETE** records not existing in the source.

```csharp
bulk.BulkSynchronize(dt);
```
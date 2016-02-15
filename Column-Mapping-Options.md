## By Name
Map columns using the name.

```csharp
bulk.ColumnMappings.Add("SourceAndDestinationName");
bulk.ColumnMappings.Add("SourceName", "DestinationName");
```

## By Ordinal
Map columns using the ordinal.

```csharp
bulk.ColumnMappings.Add(1, 1);

// Mixing Name & Ordinal
bulk.ColumnMappings.Add("FirstName", 2);
```

## By Lambda Expression
Map columns using Lambda Expressions.

```csharp
var bulk= new BulkOperation<Customer>(connection);
bulk.ColumnInputExpression = c => new { c.Code, c.Name };
bulk.ColumnOutputExpression = c => c.CustomerID;
bulk.ColumnPrimaryKeyExpression = c => c.Code;
```

## By Property Path
Map columns using a property path.

```csharp
bulk.ColumnMappings.Add("Info.Name", "Name");
bulk.ColumnMappings.Add("Info.Child1.Child2.FirstName", "FirstName");
```
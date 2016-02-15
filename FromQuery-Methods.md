## DeleteFromQuery
**DELETE** rows directly in a database table or a view using **Lambda Expressions** directly in SQL without loading data.

```csharp
var bulk = new BulkOperation<Customer>(connection);

// DELETE all customers inactive for more than 2 years
bulk.DeleteFromQuery(
c => c.Where(x => x.LastLogin < DateTime.Now.AddYears(-2)));
```

## UpdateFromQuery
**UPDATE** rows directly in a database table or a view using **Lambda Expressions** directly in SQL without loading data.

```csharp
// UPDATE all customer inactive for more than 2 years
// SET status actif to false
bulk.UpdateFromQuery(
 c => c.Where(x => x.Actif && x.LastLogin < DateTime.Now.AddYears(-2)),
 c => new Customer {Actif = false});
```
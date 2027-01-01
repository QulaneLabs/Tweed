<p align="center">
  <img src="docs/tweed-icon.png" alt="Tweed" width="120">
</p>

# Tweed

Tailored data access for your database. Tweed weaves your stored procedures, tables, views and functions into clean, fast C# code. An alternative to Entity Framework and Dapper for SQL Server stored procedures.
For .NET 8 and later, and .NET Framework 4.6.2 and later.

Install from NuGet: [Tweed](https://www.nuget.org/packages/Tweed) · [Tweed.Cli](https://www.nuget.org/packages/Tweed.Cli)

| Package | What it is |
| --- | --- |
| `Tweed` | The library your project references. |
| `Tweed.Cli` | The `tweed` command that reads the database and writes the C# code. Only for development. |

They are installed in different ways:

- `Tweed` is added to your project with `dotnet add package`. You see it in the dependencies of the project, and it travels with your application.
- `Tweed.Cli` is a tool, not a reference. You install it once per solution with `dotnet tool install`, and it is listed in `dotnet-tools.json`. You do not see it in the dependencies of the project, and it is never part of your application.

Supported engines: SQL Server 2012 and later. See [Limitations](#limitations).

- **Typed**: every procedure, table, view and function becomes C# with the names of your database.
- **Fast**: as fast as ADO.NET written by hand, with async and parallel calls. See [Speed](#speed).
- **Safe**: every value travels as a parameter. See [Security](#security).
- **Small**: one command and one configuration file. You do not write the classes, and the generated code is plain C# that you can read.

## Install

In the folder of the solution:

```
dotnet new tool-manifest
dotnet tool install Tweed.Cli
dotnet add <project> package Tweed
```

In the Package Manager Console of Visual Studio the commands are `tweed <command>`. Anywhere else, `dotnet tweed <command>`.

## First steps

1. Create the connection. Tweed asks for the server, the database and how to sign in, and tests it:

   ```
   dotnet tweed conn ShopDB
   ```

2. Generate a procedure and a table:

   ```
   dotnet tweed update --sp Sales.UspCustomerList
   dotnet tweed update --table Customer
   ```

3. Put the connection your application uses in its `appsettings.json`:

   ```json
   {
     "ConnectionStrings": {
       "ShopDB": "Data Source=localhost;Initial Catalog=ShopDB;Integrated Security=True;TrustServerCertificate=True"
     }
   }
   ```

   This is the connection your application uses when it runs. The one in `tweed.json` is separate and is only used to generate the code.

   `TrustServerCertificate=True` is for a local or known server without a public certificate.

4. Call them:

   ```csharp
   using ShopApp;

   var shopDb = new ShopDB();

   foreach (var customer in shopDb.Sales.UspCustomerList(1))
       Console.WriteLine(customer.Name);

   var active = shopDb.Customer.Where(c => c.Active).ToList();
   ```

`ShopApp` is the namespace of your project. When something changes in the database, run `dotnet tweed update`.

## Commands

| Command | What it does |
| --- | --- |
| `tweed conn` | Lists the connections. |
| `tweed conn ShopDB` | Edits the connection, or creates it. It is tested before it is saved in `tweed.json`. |
| `tweed conn ShopDB --server <s> --db <d>` | The same without questions, for scripts. |
| `tweed update` | Updates what changed in the database and deletes the code of what you removed from the list. |
| `tweed update --all` | Adds the whole database to the list and generates it. |
| `tweed update --sp <name>` | Creates or updates that procedure and adds it to the list. |
| `tweed update --table <name>` | Creates or updates that table or view and adds it to the list. |
| `tweed update --fn <name>` | Creates or updates that function and adds it to the list. |
| `tweed check` | Shows what `update` would do and what is not in the list. Writes nothing. |
| `tweed --help` | Shows the help. |

With several connections, name the one to use: `tweed update ShopDB --all`.

Tweed never runs your procedures; it only reads their definition and their columns.

## tweed.json

```json
{
  "decrypt": null,
  "connections": [
    {
      "name": "ShopDB",
      "provider": "SqlServer",
      "connectionString": "Data Source=localhost;Initial Catalog=ShopDB;Integrated Security=True",
      "procedures": [ "Sales.UspCustomerList" ],
      "tables": [ "Customer" ],
      "views": []
    }
  ]
}
```

- `name` is also the name of the generated class.
- `connectionString` is only used to generate; the application has [its own](#the-connection-of-your-application). It accepts environment variables, such as `Password=%MY_PASSWORD%`. Do not commit passwords.
- Names without a schema belong to `dbo`. They can be written in any case.
- `functions` is another list, like `views`. It appears when you add the first function.
- `decrypt` is `null` when the connection strings of your application are not encrypted. See [Encrypted connection strings](#encrypted-connection-strings).
- `namespace` is optional, next to `connections`. Without it, the generated code uses the namespace of the project.

## The files

Everything Tweed writes is in the `Tweed` folder of the project. On disk it is a single folder; Visual Studio nests the files:

```
Tweed
  ShopDB.cs
    Procedures.cs
      Sales.cs
        UspCustomerList.cs
      UspTotal.cs
    Tables.cs
      Customer.cs
    Views.cs
      CustomerSummary.cs
    Functions.cs
      Functions.Sales.cs
        FnOrderTotal.cs
  tweed.json
```

- First the kind, then the schema. What belongs to `dbo` goes directly under the kind.
- A folder cannot have two files with the same name. When a name is already taken, the new file gets its schema or its kind in front, like `Functions.Sales.cs`. The files that already exist never change their name.
- The first connection is directly in `Tweed`. Each of the others has its own folder, such as `Tweed/Billing`.
- The nesting works in SDK-style projects and does not change your `.csproj`. It is in `tweed.nesting.targets`, which Tweed writes and Visual Studio does not show. With Visual Studio open, the new files appear level by level, so the command takes a few seconds more.
- Only `tweed.json` is edited by hand. To add your own code to a generated class, write another `partial class` in a file of your own.
- Names are the ones of the database, also in columns and parameters. Characters that C# does not accept become `_`.
- `tweed.lock.json` is the control file: it keeps the date of each object, so Tweed only reads what changed.
- Commit the whole `Tweed` folder. `tweed.json`, `tweed.lock.json` and `tweed.nesting.targets` are never copied to the output of your application.
- Every class uses the namespace of the project.

## Updating Tweed

Update the tool and the package to the same version, and run `tweed update`:

```
dotnet tool update Tweed.Cli --version <version>
dotnet add <project> package Tweed --version <version>
dotnet tweed update
```

Tweed sees that the code was generated by another version and converts all of it. There is nothing to delete or ask for again: your connection and your lists stay the same. It only deletes files that it generated, after writing the new ones, and if something cannot be written it leaves everything as it was.

## Use

```csharp
using ShopApp;

var shopDb = new ShopDB();

// Procedures are grouped by schema; the ones of dbo are directly on the variable.
var customers = shopDb.Sales.UspCustomerList(1);
var same = await shopDb.Sales.UspCustomerListAsync(1, timeout: 120);

// Tables and views. Only the columns used in Select are read.
var names = shopDb.Customer
    .Where(c => c.Active && c.Name.StartsWith("A"))
    .OrderBy(c => c.Name)
    .Select(c => new { c.Id, c.Name })
    .ToList();
```

### The connection of your application

`new ShopDB()` looks for the connection with that name in the application that is running, also when the generated code is in another project:

```json
{
  "ConnectionStrings": {
    "ShopDB": "Data Source=MyServer;Initial Catalog=ShopDB;..."
  }
}
```

- It looks where ASP.NET Core does: first the environment variables (`ConnectionStrings__ShopDB`), then `appsettings.{Environment}.json` and then `appsettings.json`. In .NET Framework, in `<connectionStrings>` of the `Web.config` or `App.config`.
- It is read once. Restart the application after changing it.
- If it is missing, the error says the name and the file.
- When it is somewhere else (user secrets, a vault), pass it: `new ShopDB(connectionString)`. It is used as it is.
- `tweed.json` is never read by the application.

### Encrypted connection strings

If the connection strings of your application are encrypted, replace the `null` of `decrypt` in `tweed.json` with the method that decrypts them, and run `tweed update`:

```json
{
  "decrypt": "ShopApp.Security.Decrypt",
  "connections": [ ... ]
}
```

It is a static method of yours that receives the connection string of that name and returns the one to use:

```csharp
namespace ShopApp
{
    public static class Security
    {
        public static string Decrypt(string connectionString) { ... }
    }
}
```

- `new ShopDB()` finds the connection, calls your method once and keeps the result in memory.
- The method must be in the project of the generated code, or in one it references.
- If your method fails, its error arrives as it is. The messages of Tweed never show the connection string.
- It is only for the application. The connection string of `tweed.json`, which the commands use, is not encrypted: use an environment variable for its password.

### Calls

The kind is only in the files: in C# you write `shopDb.Sales.UspCustomerList(...)` and `shopDb.Customer`.

### Procedures

| The procedure | What the method returns |
| --- | --- |
| Returns rows, even with a single column | `List<UspCustomerList_Result>` |
| Returns several result sets | An object with `Result1`, `Result2`... |
| Returns no rows | `int?`, the number of affected rows |
| Has OUTPUT parameters | An object with one property per OUTPUT, and `List` with the rows |

OUTPUT parameters arrive with their type. There is nothing to declare before the call:

```csharp
// CREATE PROCEDURE Sales.UspOrderList @CustomerId int, @Total decimal(18,2) OUTPUT, @Message nvarchar(200) OUTPUT
var result = shopDb.Sales.UspOrderList(1);

decimal? total = result.Total;
string message = result.Message;
foreach (var order in result.List) Console.WriteLine(order.Id);

// When the procedure also reads the value of an OUTPUT parameter:
var next = shopDb.Sales.UspOrderList(1, Total: 100);
```

- If it returns several result sets, the object has `Result1`, `Result2`... instead of `List`. If it returns no rows, it has `RowsAffected`.
- The number of affected rows is null when the procedure uses `SET NOCOUNT ON`, because SQL Server does not report it.
- A null parameter is sent as NULL, also when the procedure has a default value for it.
- The default timeout is 30 seconds. Every method accepts `timeout:`.

### Functions

They are called like procedures. A scalar function returns its value, and a table-valued one returns a `List`:

```csharp
decimal? total = shopDb.Sales.FnOrderTotal(1);
var lines = await shopDb.Sales.FnOrderLinesAsync(1);
```

### Tables and views

`Where`, `OrderBy`, `OrderByDescending`, `Take` and `Select` are translated to SQL. The query runs with `ToList`, `FirstOrDefault`, `Count` or `Any`, or their Async versions. They are read-only: use procedures to write.

`Where` accepts comparisons, `&&`, `||`, `!`, `Contains`, `StartsWith`, `EndsWith`, `string.IsNullOrEmpty` and `list.Contains(c.Id)`. Anything else throws `NotSupportedException` instead of reading the whole table. NULL follows the rules of C#: `c.City != 5` includes the rows without city.

### Async and parallel calls

Every method has an Async version that accepts a `CancellationToken`. Every call opens and closes its own connection, so one instance can be shared by any number of simultaneous calls:

```csharp
var customers = shopDb.Sales.UspCustomerListAsync(1);
var products = shopDb.Product.Where(p => p.Active).ToListAsync();
await Task.WhenAll(customers, products);
```

The connections come from the ADO.NET pool, 100 by default (`Max Pool Size`). Tweed does not create threads: while the database works, async calls do not use any.

### Transactions

What is called on `tx` is saved all together, or not at all:

```csharp
using (var tx = shopDb.BeginTransaction())
{
    tx.Sales.UspOrderAdd(1);
    tx.Sales.UspStockUpdate(1);
    tx.Commit();
}
```

- If something fails, the `using` ends without `Commit`: everything is undone and the original error arrives as it is.
- Only what is called on `tx` is part of the transaction. What is called on `shopDb` is not.
- Async: `using (var tx = await shopDb.BeginTransactionAsync())` and `await tx.CommitAsync()`.
- The calls of a transaction share one connection, so wait for each one before the next. `Task.WhenAll` is for calls outside a transaction.
- If a procedure undoes the transaction, the next call fails instead of being saved on its own.
- `BeginTransaction` accepts an `IsolationLevel`; by default, `ReadCommitted`. `TransactionScope` also works, with `TransactionScopeAsyncFlowOption.Enabled` for async calls.

### Errors

Errors of SQL Server arrive as `SqlException`, without changes, also when they happen after the procedure returned rows. Tweed does not hide, log or retry them.

## Security

Tweed guarantees that what it runs cannot be injected:

- Every value, in procedures, functions and `Where`, travels as a typed parameter. It is never part of the SQL text.
- The names of procedures, functions, tables and columns come from the generated code, never from a value.
- There is no method that accepts SQL as text.
- `%`, `_` and `[` in `Contains`, `StartsWith` and `EndsWith` are searched as text, not as wildcards.

Each version is tested with injection attacks on procedures, on functions, on each form of `Where` and on `Select`.

The SQL inside a procedure belongs to its author. If a procedure joins its parameters into dynamic SQL, it can be injected no matter who calls it; use `sp_executesql` with parameters there.

## Speed

### On a production server

A procedure that returns about 8,800 rows of 28 columns, called from a Windows server against a production SQL Server database. Less is better.

| | Tweed | ADO.NET by hand | Dapper | EF 6 |
| --- | ---: | ---: | ---: | ---: |
| Work to read the rows and build the objects (ms) | **83** | 83 | 101 | 94 |
| Memory used by a call (KB) | **8,372** | 9,850 | 10,059 | 9,623 |

- The time the procedure takes in SQL Server is separate and the same for every library, and the total of a call depends on it. It is not part of this measurement, which compares only what each library does with the rows once it receives them.
- **The work and the memory are what a library decides.** Tweed did less work than Dapper and EF 6 in each of the three runs, and used the least memory. In work it is tied with ADO.NET written by hand.
- **The first call of an application** took 4.4 s in two runs with EF 6, which prepares its model, and 2.1 and 3.2 s with Tweed. These times do include the procedure, about two seconds. The first call of Dapper was not measured.
- This is one case: a large and wide result. The tables below have others, and your numbers depend on your procedures, your network and your server.

The work of each run, in milliseconds:

| Run | Tweed | ADO.NET by hand | Dapper | EF 6 |
| --- | ---: | ---: | ---: | ---: |
| 1 | 81 | 80 | 105 | 85 |
| 2 | 83 | 83 | 101 | 94 |
| 3 | 83 | 84 | 100 | 97 |

How it was measured, to repeat it:

- All of them run in the same process, with the same connection, parameters and day of data, and take turns to go first. Each run calls the procedure three times with each one, after a first call that does not count, and takes the median. The table above has the median of the three runs.
- Dapper fills the same class that Tweed generates. EF 6 uses its own class and its own SQL Server library, and it does not track the objects of a procedure. The rows and the 28 columns were compared and are the same in all three. ADO.NET by hand reads the values without building objects.
- The response arrives when `ExecuteReader` returns, with the first row ready to read. SqlClient reports that moment in its diagnostic events, so the calls are not changed.
- The work is the processor time of the thread from that moment until the list is complete. It does not count the time waiting for SQL Server or for the network.
- Dapper 2.1.66 and Entity Framework 6.4.4 (EF 6). Entity Framework Core was not measured.
- .NET 11 on Windows, with `TieredCompilation` off so that all the code is optimized from the start.

### By size of the result

Median time of the whole call, in milliseconds, with the database on the same machine and a procedure that does almost nothing. Less is better.

| | Rows | Tweed | ADO.NET by hand | Dapper | EF 6 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Procedure | 10 | 0.38 | 0.37 | 0.40 | 0.67 |
| Procedure | 1,000 | 1.10 | 1.09 | 1.16 | 1.35 |
| Procedure | 100,000 | 67.0 | 66.7 | 69.1 | 67.7 |
| Procedure, Async | 10 | 0.50 | 0.49 | 0.50 | 0.70 |
| Procedure, Async | 1,000 | 1.36 | 1.35 | 1.29 | 1.74 |
| Procedure, Async | 100,000 | 74.9 | 80.5 | 72.7 | 99.8 |
| Table with Where | 10 | 0.42 | 0.39 | 0.41 | 0.74 |
| Table with Where | 1,000 | 1.25 | 1.21 | 1.26 | 2.22 |
| Table with Where | 100,000 | 65.7 | 66.3 | 67.1 | 247.0 |
| Where and Select of 2 columns | 10 | 0.50 | 0.45 | 0.47 | 0.92 |
| Where and Select of 2 columns | 1,000 | 0.81 | 0.77 | 0.78 | 1.18 |
| Where and Select of 2 columns | 100,000 | 37.0 | 37.1 | 38.0 | 37.3 |

Entity Framework tracks the objects of a table by default. With `AsNoTracking`, EF 6 takes 0.73, 1.58 and 68.8 ms in the table with `Where`.

Memory used by a call, in KB:

| | Rows | Tweed | ADO.NET by hand | Dapper | EF 6 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Procedure | 10 | 7 | 6 | 8 | 54 |
| Procedure | 1,000 | 207 | 206 | 319 | 494 |
| Procedure | 100,000 | 21,319 | 21,319 | 32,591 | 45,580 |
| Table with Where | 10 | 10 | 7 | 8 | 92 |
| Table with Where | 1,000 | 210 | 207 | 320 | 1,576 |
| Table with Where | 100,000 | 21,324 | 21,337 | 32,597 | 147,608 |

- Differences of a few percent are noise: Tweed, Dapper and ADO.NET by hand are tied. They all spend most of the time waiting for SQL Server.
- Tweed takes less time than EF 6 in small and medium results. In very large results the time is that of reading the rows, and they are close, except in a table that EF 6 tracks.
- The translation of each `Where` and `Select` is kept and used again. Only the values change, and they are never kept.
- Measured with .NET 10, Microsoft.Data.SqlClient 7.1.2, Dapper 2.1.100, Entity Framework 6.5.2 and SQL Server 2022 on the same Linux machine (4 cores), with a row of 8 columns. Every call opens its connection from the pool. With a real network the differences are smaller.

### What you gain

- **The speed of code written by hand.** Tweed reads your data as fast as ADO.NET written by hand, without you writing or maintaining it.
- **Less memory with large results.** When a procedure returns many rows, Tweed uses less memory than Dapper and EF 6, so your server has more room for everything else.
- **No classes and no mapping to write.** One command creates them from your database, and the compiler tells you when something no longer matches.
- **Nothing in the way.** The time of a call is set by your procedure, and it is the same with any library. Tweed adds as little as possible on top of it.

## Procedures with several SELECTs

Many procedures return one SELECT or another, with `IF ... ELSE ...`. Tweed generates a single class for all of them: the first SELECT decides the columns, and a column accepts null if any of them can return it.

When the SELECTs are not identical, the class is generated with a warning that says what is different. `tweed check` shows it again:

```
warning: Sales.UspDocumentList: its SELECTs are not identical. Number is int and bigint: the class uses long; NULL has no type in some of them: DueDate.
```

- `NULL AS DueDate` has no type, so Tweed uses the type of the other SELECTs. To avoid the warning, write `CONVERT(datetime, NULL) AS DueDate`.
- A value that does not fit the type of the class is an error with the name of the column, never a silent change.
- To read the columns, Tweed asks SQL Server with `SET FMTONLY ON`, which does not run the statements. If the procedure, or one it calls, contains `SET FMTONLY`, Tweed does not try, because that would run it. Remove that line.

## Procedures SQL Server cannot describe

SQL Server cannot describe the result of procedures that use temp tables or dynamic SQL, and it only describes the first result set.
Tweed shows a warning for the ones it cannot describe. Declare their result in the connection, in `tweed.json`:

```json
"results": {
  "Sales.UspReport": [
    { "Id": "int", "Name": "nvarchar(50)?" },
    { "Total": "decimal(18,2)" }
  ]
}
```

A trailing `?` means the column accepts NULL. Use `[]` for a procedure that returns no rows.

## Limitations

Tweed says it, with a warning when it generates or an error when it runs:

- Procedures that use temporary tables or dynamic SQL, or that SQL Server cannot describe for another reason, need their columns in `results`. See the section above.
- `geography`, `geometry`, `hierarchyid` and cursor parameters are not supported. A table with one of those columns is not generated; use a view without it.
- A `decimal` with more than 28 or 29 digits does not fit the `decimal` of C#, and reading it is an error.
- A list in `Where` accepts up to 2,000 values. For more, use a procedure with a table-valued parameter.
- If a procedure or a table changes and you do not run `tweed update`, a column that is missing or has another type is an error when it is read. `tweed check` shows what changed.

Tweed does not say it, so keep it in mind:

- Only the first result set of a procedure is generated. To read the others, declare them in `results`.
- The value of `RETURN` and the messages of `PRINT` are not available. Use an OUTPUT parameter.
- A null parameter is sent as NULL, and not as the default value of the procedure.
- SQL Server sends a long `FOR JSON` or `FOR XML` in several rows. Join the text of all of them.
- Tables and views are read-only.

Tested with SQL Server 2022 on .NET 8 and .NET 10. For .NET Framework 4.6.2 and later, Tweed compiles but the tests have not been run there yet. Azure SQL has not been tested.

Documentation: https://qulane.com/tweed

Questions or problems: support@qulane.com

Copyright (c) 2026 Qulane Creative Solutions Inc. Free for personal and commercial use, also inside the applications you sell. The code Tweed generates is yours. You cannot distribute changed versions of Tweed. See LICENSE.md.

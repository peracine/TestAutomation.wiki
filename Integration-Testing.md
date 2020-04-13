>Integration testing focuses on interactions between components or systems.  
>ISTQB

## Strategies
**Big bang**  
All components or modules are integrated simultaneously, after wich everything is tested as a whole.

**Bottom up**  
Testing takes place from the bottom of the control flow upwards.

**Top down**  
Testing takes place from top to bottom, following the control flow.

**Hybrid (sandwich)**  
Mix between top down and bottom up.

[[images/IntegrationTests_TD-BU.png]]  
_A driver is a component that act as temporary replacement for a calling module and give the same output as that of the actual product. It can be a http client for an API or a web driver for a user interface._

## Database mocking  
Testing against a physical database presents several drawbacks:  
+ Slow
+ Erratic tests (concurrencies...)
+ Obscure tests (inconsistencies after CRUD...)
 
EF Core comes with an in-memory ~database~ collection of tables. As it specified in the documentation ```Microsoft.EntityFrameworkCore.InMemory``` [is not a relational database](https://docs.microsoft.com/en-us/ef/core/miscellaneous/testing/in-memory#inmemory-is-not-a-relational-database). Microsoft suggests using ```Microsoft.Data.Sqlite``` instead of the default in-memory database provided by EF. Creating an in-memory database and seeding data is really easy and makes tests more reliable.    
Other in-memory and open source alternatives:  [LiteDB](https://www.litedb.org) (NoSQL), [Memstate](https://memstate.io/) (ACID).

## Server mocking
.Net Core 3.0 came with a new feature [WebApplicationFactory](https://docs.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.mvc.testing.webapplicationfactory-1) bootstrapping an application and facilitating the configuration for integration tests.

https://docs.microsoft.com/en-us/aspnet/core/test/integration-tests?view=aspnetcore-3.1
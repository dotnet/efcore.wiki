# Entity Framework Core (EF Core)

Below is the roadmap for EF Core. Please note that feature plans are all subject to change. As with any project of this size it is difficult to predict exactly when things will land. Even so, we think it's important to be as open and transparent as possible about our plans so that our users can have the right expectations and create their own plans accordingly.

## Schedule

The schedule for EF Core is in-sync with the .NET Core and ASP.NET Core schedule [which you can find here](https://github.com/aspnet/Home/wiki/Roadmap). 

## Next release: EF Core 2.1

### Features we have committed to complete:

* [GroupBy translation](https://github.com/aspnet/EntityFrameworkCore/issues/2341)
* [System.Transactions support](https://github.com/aspnet/EntityFrameworkCore/issues/5595)
* [Cosmos DB provider](https://github.com/aspnet/EntityFrameworkCore/issues/8443)
* [UWP testing](https://github.com/aspnet/EntityFrameworkCore/issues/9281)
* [Always Encrypted testing](https://github.com/aspnet/EntityFrameworkCore/issues/9193)
* [Initial column ordering in migrations and EnsureCreated](https://github.com/aspnet/EntityFrameworkCore/issues/2272)
* [Include for derived types](https://github.com/aspnet/EntityFrameworkCore/issues/3910)
* [Richer Application Insights integration for EF Core](https://github.com/aspnet/EntityFrameworkCore/issues/8272)

### Stretch goals (we will do our best to complete or at least make good progress on these):

* [Lazy loading](https://github.com/aspnet/EntityFrameworkCore/issues/3797)
* [Read-only view types in the model](https://github.com/aspnet/EntityFrameworkCore/issues/9290) 
* [Type conversions](https://github.com/aspnet/EntityFrameworkCore/issues/242)
* [Data seeding](https://github.com/aspnet/EntityFrameworkCore/issues/629)
* [Some lifecyle hooks (e.g. object materialized, connection opened)](https://github.com/aspnet/EntityFrameworkCore/issues/626)
* [Reduce n+1 queries](https://github.com/aspnet/EntityFrameworkCore/issues/9282)
* [Consolidate navigation processing in query](https://github.com/aspnet/EntityFrameworkCore/issues/7773)
* [Update model from database](https://github.com/aspnet/EntityFrameworkCore/issues/831)

## Past Releases

Information about [features included in past releases](https://docs.microsoft.com/en-us/ef/core/what-is-new/) has been moved to the product documentation.

## Backlog

Because EF Core is a new code base, the presence of a feature in Entity Framework 6 does not mean that the feature is implemented in EF Core. For more information, see [Compare EF Core & EF6](https://docs.microsoft.com/en-us/ef/efcore-and-ef6/index)

We have provided a list of features that we think are important but are not yet implemented. This is by no means an exhaustive list.

### Critical O/RM features

These are things we think we need before we can say EF Core is the recommended version of EF for everyone. Until we implement these features, although EF Core will be a valid option for many applications (especially on platforms like .NET Core where EF6.x does not work), for many applications the lack of these features will make EF6.x a better choice.

* Query
  * **GroupBy translation ([#2341](https://github.com/aspnet/EntityFrameworkCore/issues/2341))** enables the translation to of the LINQ GroupBy operator to SQL GROUP BY in cases in which the semantics match, in particular when used with aggregate functions.
  * **Lazy loading ([#3797](https://github.com/aspnet/EntityFramework/issues/3797))** enables navigation properties to be automatically populated from the database when they are accessed. 
  * **Raw SQL queries for non-Model types([#1862](https://github.com/aspnet/EntityFrameworkCore/issues/1862))**  allows a raw SQL query to be used to populate types that are not part of the model (typically for denormalized view-model data).

* Database schema management 
  * **Visual Studio wizard for reverse engineering ([#5837](https://github.com/aspnet/EntityFramework/issues/5837))**, that allows you to visually configure connection, select tables, etc. when creating a model from an existing database.
  * **Update model from database ([#831](https://github.com/aspnet/EntityFramework/issues/831))** allows a model that was previously reverse engineered from the database to be refreshed with changes made to the schema.

* Modelling
  * **Stored procedure mapping ([#245](https://github.com/aspnet/EntityFramework/issues/245))** allows EF to use stored procedures to persist changes to the database (`FromSql` already provides good support for using a stored procedure to query).
  * **Improved view mapping** allows EF to automatically reverse engineer views from the database or maintain them using migrations.
 
### High priority features

There are many features on our backlog and this is by no means an exhaustive list. These features are high priority but we think EF Core would be a compelling release for the vast majority of applications without them:

* Modelling
  * **More flexible property mapping ([#240](https://github.com/aspnet/EntityFramework/issues/240))**, such as constructor parameters, get/set methods, property bags, etc.
  * **Simple type conversions ([#242](https://github.com/aspnet/EntityFramework/issues/242))** such as string => xml.
  * **Many-to-many relationships ([#1368](https://github.com/aspnet/EntityFramework/issues/1368))** without join entity. You can already [model a many-to-many relationship with a join entity](https://docs.efproject.net/en/latest/modeling/relationships.html#many-to-many).
  * **Alternate inheritance mapping patterns** for relational databases, such as table per type (TPT) and table per concrete type TPC.
  * **Spatial data types ([#1100](https://github.com/aspnet/EntityFramework/issues/1100))** such as SQL Server's `geography` & `geometry`.
  * **Visualizing a model ([#1027](https://github.com/aspnet/EntityFramework/issues/1027))** to see a graphical representation of the code-based model.

* CRUD
  * **Seed data ([#629](https://github.com/aspnet/EntityFramework/issues/629))** allows the database to be automatically populated with initial data during migrations.
  * **ETag-style concurrency token support** provides a uniform coding pattern for managing concurrency that is independent of the configuration of the model.
  * **Eager loading rules** allow a default set of related data to always be retrieved when an entity is queried.
  * **Filtered loading** allows a subset of related entities to be loaded. ***This has been addressed by global query filters in EF Core 2.0 Preview 1***
  * **Simple command interception** provides an easy way to read/write commands before/after they are sent to the database.

* Providers
  * **Azure Table Storage**
  * **Redis**
  * **Other non-relational databases**

* Platforms
  * **Universal Windows Platform (UWP)** currently works for local development but there are issues with the .NET Native tool chain that the EF and .NET Native teams are working to address.
  * **Xamarin** works in some scenarios but has not been fully tested as a supported scenario.

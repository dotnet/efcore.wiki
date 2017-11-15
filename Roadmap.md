Below is the roadmap for EF Core. Please note that feature plans are all subject to change. As with any project of this size it is difficult to predict exactly when things will land. Even so, we think it's important to be as open and transparent as possible about our plans so that our users can have the right expectations and create their own plans accordingly.

## Schedule

The schedule for EF Core is in-sync with the .NET Core and ASP.NET Core schedule [which you can find here](https://github.com/aspnet/Home/wiki/Roadmap). 

## Next release: EF Core 2.1

### Features we have committed to complete

* [GroupBy translation](https://github.com/aspnet/EntityFrameworkCore/issues/2341)
* [System.Transactions support](https://github.com/aspnet/EntityFrameworkCore/issues/5595)
* [Cosmos DB provider](https://github.com/aspnet/EntityFrameworkCore/issues/8443)
* [Sample Oracle provider](https://github.com/aspnet/EntityFrameworkCore/issues/9442)
* [UWP testing](https://github.com/aspnet/EntityFrameworkCore/issues/9281)
* [Always Encrypted testing](https://github.com/aspnet/EntityFrameworkCore/issues/9193)
* [Initial column ordering in migrations and EnsureCreated](https://github.com/aspnet/EntityFrameworkCore/issues/2272)
* [Include for derived types](https://github.com/aspnet/EntityFrameworkCore/issues/3910)
* [Richer Application Insights integration](https://github.com/aspnet/EntityFrameworkCore/issues/8272)

### Stretch goals 

We will do our best to complete or at least make good progress on these:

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

We use the [Backlog Milestone](https://github.com/aspnet/EntityFrameworkCore/issues?q=is%3Aopen+is%3Aissue+milestone%3ABacklog+sort%3Areactions-%2B1-desc) in our issue tracker to maintain a detailed list of issues and features. Customers can comment and up-vote these.

We tend to leave issues open that we reasonably expect we will work on at some point, or that someone of the community could tackle, but that does not imply a specific intent to resolve them in a specific timeframe until we assign them to a specific milestone as part of our [release planning process](release-planning-process). 

Even then, plans can change: Priorities can change, release schedules change, resources change… everything changes. We don’t have enough information about the future to be able to say that feature X will be resolved by time/release Y. But if we plan to never implement a feature, then we’ll close the issue. So if an issue is open, then we likely plan to get to it at some point.

Because EF Core is a new codebase, the presence of a feature in Entity Framework 6 does not mean that the feature is implemented in EF Core. For more information, see [Compare EF Core & EF6](https://docs.microsoft.com/en-us/ef/efcore-and-ef6/index)

We have defined a list of features that we think are important but are not yet implemented. This is by no means an exhaustive list.

### Critical O/RM features

These are things we think we need before we can say EF Core is the recommended version of EF for **everyone**. Until we implement these features, although EF Core will be a valid option for many applications (especially on platforms like .NET Core where EF 6 does not work), for many applications the lack of these features will make EF 6 a better choice.

* Query
  * **GroupBy translation ([#2341](https://github.com/aspnet/EntityFrameworkCore/issues/2341))** enables the translation to of the LINQ GroupBy operator to SQL GROUP BY in cases in which the semantics match, in particular when used with aggregate functions.
  * **Lazy loading ([#3797](https://github.com/aspnet/EntityFramework/issues/3797))** enables navigation properties to be automatically populated from the database when they are accessed. 
  * **Raw SQL queries for non-Model types([#1862](https://github.com/aspnet/EntityFrameworkCore/issues/1862))**  allows a raw SQL query to be used to populate types that are not part of the model (typically for denormalized view-model data).

* Database schema management 
  * **Visual Studio wizard for reverse engineering ([#5837](https://github.com/aspnet/EntityFramework/issues/5837))**, that allows you to visually configure connection, select tables, etc. when creating a model from an existing database.
  * **Update model from database ([#831](https://github.com/aspnet/EntityFramework/issues/831))** allows a model that was previously reverse engineered from the database to be incrementally updated with changes made to the schema.

* Modelling
  * **Stored procedure mapping ([#245](https://github.com/aspnet/EntityFramework/issues/245))** allows EF to use stored procedures to persist changes to the database (`FromSql` already provides good support for using a stored procedure to query).
  * **Improved view mapping** allows EF to automatically reverse engineer views from the database or maintain them using migrations.
 
### High priority features

There are many features on our backlog and this is by no means an exhaustive list. These features are high priority but we think EF Core would be a compelling release for the vast majority of applications without them:

* Creating a model
  * **More flexible property mapping ([#240](https://github.com/aspnet/EntityFramework/issues/240))**, such as constructor parameters, get/set methods, property bags, etc.
  * **Simple type conversions ([#242](https://github.com/aspnet/EntityFramework/issues/242))** such as string => xml.
  * **Many-to-many relationships ([#1368](https://github.com/aspnet/EntityFramework/issues/1368))** without join entity. You can already [model a many-to-many relationship with a join entity](https://docs.microsoft.com/en-us/ef/core/modeling/relationships#many-to-many).
  * **Alternate inheritance mapping patterns** for relational databases, such as table per type (TPT, [#2266](https://github.com/aspnet/EntityFrameworkCore/issues/2266)) and table per concrete type (TPC, [#3170](https://github.com/aspnet/EntityFrameworkCore/issues/3170)). Table per hierarchy (TPH) is already supported.
  * **Spatial data types ([#1100](https://github.com/aspnet/EntityFramework/issues/1100))** such as SQL Server's `geography` & `geometry`.
  * **Visualizing a model ([#1027](https://github.com/aspnet/EntityFramework/issues/1027))** to see a graphical representation of the code-based model.

* Saving Data
  * **Data Seeding ([#629](https://github.com/aspnet/EntityFramework/issues/629))** allows specifying an initial set of data to be used to populate the database.
  * **ETag-style concurrency token support** provides a uniform coding pattern for managing concurrency that is independent of the configuration of the model.
  * **Eager loading rules** allow a default set of related data to always be retrieved when an entity is queried.
  * **Simple command interception (part of [#626](https://github.com/aspnet/EntityFrameworkCore/issues/626))** provides an easy way to read/write commands before/after they are sent to the database.

* Providers
  * **Non-relational databases**

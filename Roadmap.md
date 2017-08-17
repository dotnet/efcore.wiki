# Entity Framework Core (EF Core)

Below is the roadmap for EF Core. Please note that feature plans are all subject to change. As with any project of this size it is difficult to predict exactly when things will land. Even so, we think it's important to be as open and transparent as possible about our plans so that our users can have the right expectations and create their own plans accordingly.

## Schedule

The schedule for EF Core is in-sync with the .NET Core and ASP.NET Core schedule [which you can find here](https://github.com/aspnet/Home/wiki/Roadmap). 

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

## EF Core 2.0 

Major features that have been completed:

* **Simplification of architecture for services and providers ([#7457](https://github.com/aspnet/EntityFramework/issues/7457))** - Allows EF Core and its providers to use DI in a simpler and more efficient way.
* **Owned types** are types that have a strong dependency relationship with another type, the owner. Conceptually their identity is dependent on the identity of the owner. This feature enables having the same .NET class reused in different parts of the model and mapped to different relational tables. It is used to also support a superset of the scenarios that were supposed by complex types in EF6 ([#246](https://github.com/aspnet/EntityFramework/issues/246)). 
* **Table splitting**: allows two ore more entity types that have a 1:0..1 relationship to be mapped to different columns in the same table. In combination with owned types, it allows properties of owned type to be store inline with the properties of the owner. 
* **GroupJoin improvements ([#2546](https://github.com/aspnet/EntityFramework/issues/2546))** - This work improves the SQL that is generated for group joins. Group joins are most often a result of sub-queries on optional navigation properties.
* **Improved LINQ Translation (various issues)** - Enables more queries to successfully execute, with more logic being evaluated in the database (rather than in-memory) and less data unnecessarily being retrieved from the database.
* **EF.Functions.Like() ([#2850](https://github.com/aspnet/EntityFramework/issues/2850))** - Allows for string matching with wildcards to be translated to SQL or evaluated in memory.
* **Global query filters ([#5774](https://github.com/aspnet/EntityFramework/issues/5774))** - Allows a vertical filter to be configured for an entity type. This filter then applies to all queries, including eager loading (i.e. `Include()`).
 * **DbContext Pooling ([#6923](https://github.com/aspnet/EntityFramework/issues/6923))** - Provides a performance boost by enabling `DbContext` instances to be reused instead of always being created from scratch.
* **Explicitly compiled queries ([#8449](https://github.com/aspnet/EntityFramework/issues/8449))** - Allow for query expressions to be associated with a delegate so that they can be compiled once and executed multiple times without incurring in the cost of cache key computations and cache lookups.
* **Move SQLite provider to SQLitePCL.raw ([Microsoft.Data.Sqlite#21](https://github.com/aspnet/Microsoft.Data.Sqlite/issues/21))** - This gives us a more robust solution in Microsoft.Data.Sqlite for distributing native SQLite binaries on different platforms.
* **Self-contained type mappings ([#7434](https://github.com/aspnet/EntityFramework/issues/7434))** - Makes it simpler to extend the type mapper to handle additional types, by allowing fluent API configuration for an entity to be factored into a class that implements `IEntityTypeConfiguration<TEntity>`.
* **String interpolation in raw SQL queries** - Allows interpolated strings to be correctly parameterized when passed to `FromSql` and `ExecuteSqlCommand`.
* **Only one provider per model [#7166](https://github.com/aspnet/EntityFramework/issues/7166))** - Significantly augments how providers can interact with the model and simplifies how conventions, annotations and fluent APIs work with different providers.
* **Consolidated logging and diagnostics ([#218](https://github.com/aspnet/EntityFramework/issues/218), [#7217](https://github.com/aspnet/EntityFramework/issues/7217) and others)**
* **Hooks for pluralization and singularization in reversen engineering** allows for a developer to register a design-time service that performs pluralization and singularization of table names into entity type and navigation property names. 

Features in which we made some progress but didn't complete for RTM:

* **Application Insights integration ([#8272](https://github.com/aspnet/EntityFramework/issues/8272))** - To provide easier access to diagnostics information that helps improve and debug applications. In the current state logging events produced by EF Core are visible, but there is richer integration with dependency collection that is not complete.
* **Data seeding ([#629](https://github.com/aspnet/EntityFramework/issues/629))** - Allow initial data for database to be specified in the model and automatically populated in the database.

Features originally considered but for which we have made no progress and are essentially postponed:

* **Raw SQL queries for non-entity types ([#1862](https://github.com/aspnet/EntityFramework/issues/1862))** - Enables executing queries with ad-hoc mappings to types that are not in the model.
* **Azure Search integration** - Allows you to make use of search indexes in Azure Search when querying data. Transparently synchronizes index data during data update operations.
* **Update model from database ([#831](https://github.com/aspnet/EntityFramework/issues/831))** - Allows you to incrementally update a model, that was previously reverse engineered from a database, with changes that were since made to the database schema. This allows you to update the model to match the current schema, without loosing any changes that were manually made to the model after it was reverse engineered.
* **Life-cycle hooks ([#626](https://github.com/aspnet/EntityFramework/issues/626))** - Including events for when entity are created (`ObjectMaterialized` from EF6.x), database command interception, running an additional command on connection open.     
* **Simple Logging API ([#1199](https://github.com/aspnet/EntityFramework/issues/1199))** - We want a simple way to log the SQL being executed (like `Database.Log` from EF6.x). We also want a simple way to view everything being logged.
* **GroupBy translation [#2341](https://github.com/aspnet/EntityFramework/issues/2341)** - Allows translating LINQ queries with GroupBy() operator that project to aggregate functions to be translated to SQL queries with GROUP BY.

Features originally considered but that we have no plan to pursue, at least for now:

* **ODBC-based providers ([#7432](https://github.com/aspnet/EntityFramework/issues/7432))** - This would allow an EF Core provider to be authored for databases that have an ODBC provider (but may not have a database specific ADO.NET provider).

## EF Core 1.1 (Released)

The following features are already implemented and included in the 1.1 release.

* **Explicit Loading** allows you to trigger population of a navigation property on an entity that was previously loaded from the database.
* **DbSet.Find** provides an easy way to fetch an entity based on its primary key value.
* **Connection resiliency** automatically retries failed database commands. This is especially useful when connection to SQL Azure, where transient failures are common.
* **EntityEntry APIs from EF6.x** such as `Reload`, `GetModifiedProperties`, `GetDatabaseValues` etc.
* **Field mapping** allows you to configure a backing field for a property. This can be useful for read-only properties, or data that has Get/Set methods rather than a property.
* **Memory-Optimized Tables** are a feature of SQL Server. You can specify that the table an entity is mapped to is memory-optimized. When using EF Core to create and maintain a database based on your model (either with migrations or `Database.EnsureCreated()`), a memory-optimized table will be created for these entities. 
* **Simplified service replacement** makes it easier to replace internal services that EF uses.

## EF Core 1.0 (Released)

The following features are already implemented and included in the 1.0 release.

* Modelling
  * **Basic modelling** based on POCO entities with get/set properties. The common property types from the BCL are supported (`int`, `string`, etc.).
  * **Built-in conventions** that build an initial model based on the shape of the entity classes.
  * **Fluent API** allows you to override the `OnModelCreating` method on your context to further configure the model that was discovered by convention.
  * **Data annotations** are attributes that can be added to your entity classes/properties and will influence the EF model (i.e. adding [Required] will let EF know that a property is required).
  * **TPH inheritance pattern** allows entities in an inheritance hierarchy to be saved to a single table using a discriminator column to identify they entity type for a given record in the database.
  * **Relationships** between entities based on navigation and foreign key properties.
  * **Shadow state properties** (properties that are part of the model but do not have a corresponding property in the CLR class).
  * **Alternate keys** and the ability to define a relationship that targets an alternate key.
  * **Model validation** that detects invalid patterns in the model and provides helpful error messages.
  * **Key value generation** including client-side generation and database generation.
  * **Relational: Table mapping** allows entities to be mapped to tables/columns.
		
* Change Tracking
  * **Snapshot change tracking** based on recording the original values of an entity when it is retrieved from the database.
  * **Notification change tracking** allows your entities to notify the change tracker when property values are modified.
  * **Accessing tracked state** of entities (via `DbContext.Entry` and `DbContext.ChangeTracker`).
  * **Attaching detached entities/graphs**. The new `DbContext.AttachGraph` API helps re-attach entities to a context in order to save new/modified entities.
		
* SaveChanges
  * **Basic save functionality** allows changes to entity instances to be persisted to the database.
  * **Optimistic Concurrency** protects against overwriting changes made by another user since data was fetched from the database.
  * **Async SaveChanges** can free up the current thread to process other requests while the database processes the commands issued from `SaveChanges`.
  * **Transactions** means that `SaveChanges` is always atomic (meaning it either completely succeeds, or no changes are made to the database). There are also transaction related APIs to allow sharing transactions between context instances etc.
  * **Relational: Batching of statements** provides better performance by batching up multiple INSERT/UPDATE/DELETE commands into a single roundtrip to the database.
		
* Query
  * **Basic LINQ support** provides the ability to use LINQ to retrieve data from the database.
  * **Mixed client/server evaluation** enables queries to contain logic that cannot be evaluated in the database, and must therefore be evaluated after the data is retrieved into memory.
  * **NoTracking** queries enables quicker query execution when the context does not need to monitor for changes to the entity instances (i.e. the results are read-only).
  * **Eager loading** provides the `Include` and `ThenInclude` methods to identify related data that should also be fetched when querying.
  * **Async query** can free up the current thread to process other requests while the database processes the query.
  * **Raw SQL queries** provides the `DbSet.FromSql` method to use raw SQL queries to fetch data. These queries can also be composed on using LINQ.

* Database schema management 		
  * **Database creation/deletion APIs** are mostly designed for testing where you want to quickly create/delete the database without using migrations.
  * **Relational database migrations** allow a relational database schema to evolve overtime as your model changes.
  * **Reverse engineer from database** scaffolds an EF model based on an existing relational database schema.

* Database providers
  * **EntityFramework.SqlServer** connects to Microsoft SQL Server 2008 onwards.
  * **EntityFramework.Sqlite** connects to a SQLite 3 database.
  * **EntityFramework.InMemory** is designed to easily enable testing without connecting to a real database.
  * **3rd party providers** are available for other database engines. See [Database Providers](https://docs.microsoft.com/en-us/ef/core/providers/) for a complete list.

* Platforms
  * **Full .NET** includes Console, WPF, WinForms, ASP.NET 4, etc.
  * **.NET Core (including ASP.NET Core)** targeting both Full.NET and .NET Core on Windows, OSX, and Linux.


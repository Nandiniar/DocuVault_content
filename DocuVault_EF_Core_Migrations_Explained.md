# Understanding `dotnet ef migrations add InitialCreate`

The command:

``` bash
dotnet ef migrations add InitialCreate --project DocuVault.Infrastructure --startup-project DocuVault.API --output-dir Persistence/Migrations
```

creates an **Entity Framework Core (EF Core) migration**.

In simple language, it tells .NET to examine your C# entity classes and
`DbContext`, then generate files that describe the database changes
needed to match your application model.

> **Important:** Creating a migration does not create or update the
> actual database. It only generates migration files. You apply those
> changes to the database with `dotnet ef database update`.

------------------------------------------------------------------------

## 1. What is a migration?

Imagine you are building your DocuVault application and have created a
`Document` entity:

``` csharp
public class Document
{
    public int Id { get; set; }
    public string FileName { get; set; }
    public string FileType { get; set; }
    public DateTime UploadedAt { get; set; }
}
```

You also have a `DbContext`:

``` csharp
public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options)
    {
    }

    public DbSet<Document> Documents { get; set; }
}
```

SQL Server does not automatically know that it should create a
`Documents` table just because you wrote a C# class.

EF Core migrations bridge that gap. EF Core uses your model and its
previous model snapshot to work out what database changes are needed.

For example, a migration might contain instructions equivalent to:

``` sql
CREATE TABLE Documents
(
    Id INT PRIMARY KEY IDENTITY(1,1),
    FileName NVARCHAR(MAX),
    FileType NVARCHAR(MAX),
    UploadedAt DATETIME2 NOT NULL
);
```

You do not have to write this SQL yourself in the usual workflow. EF
Core generates migration code that describes the change.

------------------------------------------------------------------------

## 2. Understand every part of the command

### Part 1: `dotnet`

``` bash
dotnet
```

This is the .NET Command Line Interface (CLI). It lets you work with
.NET projects from a terminal.

Examples:

  Command            Purpose
  ------------------ ------------------------------
  `dotnet build`     Builds a project or solution
  `dotnet run`       Runs an application
  `dotnet restore`   Restores NuGet packages
  `dotnet test`      Runs tests

Think of `dotnet` as the main command-line tool for .NET.

### Part 2: `ef`

``` bash
dotnet ef
```

`ef` refers to the Entity Framework Core command-line tools. They
provide commands for database-related development tasks, such as
creating migrations, applying migrations, listing migrations, and
generating SQL scripts.

You need the EF Core CLI tool installed to use `dotnet ef`. The projects
also need compatible EF Core packages.

### Part 3: `migrations add`

``` bash
dotnet ef migrations add
```

This tells EF Core to create a new migration.

A migration describes database changes such as:

-   Creating a table.
-   Adding or removing a column.
-   Adding a foreign key.
-   Creating an index.
-   Changing a column definition.

### Part 4: `InitialCreate`

``` bash
InitialCreate
```

This is the name you give the migration. It is simply a descriptive
label.

Examples:

  Migration name            What it describes
  ------------------------- ------------------------------------
  `InitialCreate`           Initial database structure
  `AddDocumentTable`        Adding a document table
  `AddUserTable`            Adding a user table
  `AddTenantId`             Adding tenant identification
  `AddDocumentVersioning`   Adding document versioning support

`InitialCreate` is commonly used for the first migration in a project.

### Part 5: `--project DocuVault.Infrastructure`

``` bash
--project DocuVault.Infrastructure
```

This specifies the **target project**. EF Core generates the migration
files in `DocuVault.Infrastructure`.

In a Clean Architecture solution, Infrastructure commonly contains
database implementation details, such as:

-   `DbContext`.
-   EF Core entity configurations.
-   Database repositories.
-   Migration files.

A simplified solution structure might look like this:

``` text
DocuVault/
│
├── DocuVault.Domain/
│   └── Entities/
│
├── DocuVault.Application/
│   └── UseCases and Interfaces/
│
├── DocuVault.Infrastructure/
│   ├── Persistence/
│   │   ├── ApplicationDbContext.cs
│   │   └── Migrations/
│   └── Repositories/
│
└── DocuVault.API/
    ├── Program.cs
    └── appsettings.json
```

The migration destination is Infrastructure because that is where the
database implementation is kept in this example.

### Part 6: `--startup-project DocuVault.API`

``` bash
--startup-project DocuVault.API
```

This specifies the **startup project**. EF Core builds and runs the
startup project at design time so it can obtain the application
configuration and create the `DbContext`.

For example, the API's `Program.cs` might register the context:

``` csharp
builder.Services.AddDbContext<ApplicationDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")
    )
);
```

And `appsettings.json` might contain:

``` json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=.;Database=DocuVaultDb;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
```

The API startup project can provide configuration such as the connection
string and dependency-injection setup that EF Core needs to initialize
the context.

**Remember the difference:**

  -----------------------------------------------------------------------
  Option                              Responsibility
  ----------------------------------- -----------------------------------
  `--project`                         The target project where migration
                                      files are generated

  `--startup-project`                 The project EF Core uses to
                                      initialize the application and
                                      obtain the `DbContext`
  -----------------------------------------------------------------------

This distinction is especially useful in Clean Architecture, where the
`DbContext` and the API startup code are often in different projects.

### Part 7: `--output-dir Persistence/Migrations`

``` bash
--output-dir Persistence/Migrations
```

This specifies the folder in the target project where EF Core should put
the migration files.

In this example, the files are placed under:

``` text
DocuVault.Infrastructure/
└── Persistence/
    └── Migrations/
        ├── 20261214092000_InitialCreate.cs
        ├── 20261214092000_InitialCreate.Designer.cs
        └── ApplicationDbContextModelSnapshot.cs
```

The timestamp in a migration filename is generated automatically. Your
actual timestamp and generated files may differ.

The files have these purposes:

  ----------------------------------------------------------------------------
  File                                     Purpose
  ---------------------------------------- -----------------------------------
  `InitialCreate.cs`                       Contains the migration's `Up` and
                                           `Down` operations: apply and
                                           reverse the changes

  `InitialCreate.Designer.cs`              Contains migration metadata and its
                                           target model information

  `ApplicationDbContextModelSnapshot.cs`   Records the latest EF Core model
                                           snapshot, used when comparing the
                                           model for future migrations
  ----------------------------------------------------------------------------

------------------------------------------------------------------------

## 3. What happens when you run the command?

The process is broadly:

1.  **EF Core starts.** The CLI locates and builds the relevant
    projects.
2.  **It initializes the startup project.** It uses `DocuVault.API` to
    obtain the configuration and create the `DbContext`.
3.  **It identifies the target project.** It uses
    `DocuVault.Infrastructure` as the migration destination.
4.  **It examines the model.** It reads the `DbContext`, entity classes,
    and EF Core configurations.
5.  **It compares model information.** It uses the previous model
    snapshot (if one exists) to identify changes.
6.  **It generates migration files.** It writes the migration and
    updated model snapshot under `Persistence/Migrations`.

The exact design-time process can vary depending on how the `DbContext`
is configured. For example, a project can provide an
`IDesignTimeDbContextFactory`.

------------------------------------------------------------------------

## 4. What command should you run next?

After the migration is created successfully, apply it to the database:

``` bash
dotnet ef database update --project DocuVault.Infrastructure --startup-project DocuVault.API
```

This tells EF Core to apply all pending migrations to the database
configured for the context.

The overall flow is:

``` text
C# Entity Classes and DbContext
              |
              | dotnet ef migrations add InitialCreate
              v
       Migration Files
              |
              | dotnet ef database update
              v
       SQL Server Database
       Tables and relationships
       are created or updated
```

**The key difference:**

-   `dotnet ef migrations add` = Generate files describing database
    changes.
-   `dotnet ef database update` = Apply those changes to the actual
    database.

Make sure the connection string points to the database you intend to
update before running the update command.

------------------------------------------------------------------------

## 5. What if you change an entity later?

Suppose your original entity is:

``` csharp
public class Document
{
    public int Id { get; set; }
    public string FileName { get; set; }
}
```

You create the first migration. Later, you add a `Description` property:

``` csharp
public class Document
{
    public int Id { get; set; }
    public string FileName { get; set; }
    public string Description { get; set; }
}
```

The C# model has changed, but the database has not changed yet.

Create another migration:

``` bash
dotnet ef migrations add AddDocumentDescription --project DocuVault.Infrastructure --startup-project DocuVault.API --output-dir Persistence/Migrations
```

Then apply it:

``` bash
dotnet ef database update --project DocuVault.Infrastructure --startup-project DocuVault.API
```

EF Core generates and applies the database change needed for the new
property. Depending on your nullability and configuration, the generated
column may be nullable, required, or have a default value.

------------------------------------------------------------------------

## 6. Important EF Core commands to remember

  -----------------------------------------------------------------------------------
  Command                                         What it does
  ----------------------------------------------- -----------------------------------
  `dotnet ef migrations add InitialCreate`        Creates a migration

  `dotnet ef database update`                     Applies pending migrations to the
                                                  database

  `dotnet ef migrations list`                     Lists migrations

  `dotnet ef migrations remove`                   Removes the latest migration,
                                                  generally when it has not been
                                                  applied to the database

  `dotnet ef database update PreviousMigration`   Updates the database to the
                                                  specified migration; this can roll
                                                  back later migrations

  `dotnet ef migrations script`                   Generates a SQL script from
                                                  migrations
  -----------------------------------------------------------------------------------

When working with a multi-project solution, include the appropriate
`--project` and `--startup-project` options where needed.

------------------------------------------------------------------------

## 7. Quick knowledge check

Try answering these questions:

1.  What does `--project DocuVault.Infrastructure` specify?
    -   A. Where migration files should be generated.
    -   B. Which database server to use.
    -   C. Which project should run as the API.
2.  What does `--startup-project DocuVault.API` do?
    -   A. Creates API controllers.
    -   B. Provides the application startup and configuration used to
        create the `DbContext`.
    -   C. Directly creates SQL Server tables.
3.  Does `migrations add InitialCreate` create actual tables in SQL
    Server?
    -   A. Yes.
    -   B. No. It generates migration files; `database update` applies
        them.

### Answers

1.  **A** --- It specifies the target project for the migration files.
2.  **B** --- The startup project helps EF Core initialize the
    application and obtain the `DbContext`.
3.  **B** --- You need to run `dotnet ef database update` to apply the
    migration to the database.

------------------------------------------------------------------------

## Final takeaway

Remember these two commands:

``` bash
# 1. Generate a migration
dotnet ef migrations add InitialCreate --project DocuVault.Infrastructure --startup-project DocuVault.API --output-dir Persistence/Migrations

# 2. Apply the migration to the database
dotnet ef database update --project DocuVault.Infrastructure --startup-project DocuVault.API
```

**In one sentence:** A migration is a versioned description of how your
database structure should change; creating it prepares the change, and
updating the database applies it.

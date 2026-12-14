# DocuVault -- Complete Project Development Guide

We will build **DocuVault from zero to a fully working, portfolio-ready
.NET Full Stack application**. The goal is to understand every part
rather than simply copy code.

This guide combines the complete project flow with the actual backend
setup review based on the files shared.

------------------------------------------------------------------------

# PART 1 -- Understand what we are building

## 1. What is DocuVault?

**DocuVault -- Multi-Tenant Document Management System**

Imagine a website where different companies can manage their important
documents.

For example:

-   ABC Technologies uses DocuVault.
-   XYZ Technologies also uses DocuVault.
-   Both companies have their own employees.
-   Both companies upload their own documents.

ABC might upload:

-   Employee_Policy.pdf
-   Salary_Report.xlsx
-   Company_Guidelines.docx

XYZ might upload:

-   Project_Details.pdf
-   Client_Data.xlsx
-   Technical_Document.docx

The most important requirement is:

**ABC employees must never be able to access XYZ's documents.**

This is the main concept behind our project: **Multi-Tenancy**.

## 2. Features of the application

1.  **Dashboard**
    -   Total documents
    -   Total folders
    -   Recent uploads
    -   Storage usage
2.  **Folder management**
    -   Create folders and subfolders
    -   Rename folders
    -   Delete folders
3.  **Document management**
    -   Upload documents
    -   Download documents
    -   Rename documents
    -   Delete documents
    -   Preview PDFs
4.  **User and role management**
    -   Add employees
    -   Assign roles
    -   Manage permissions
5.  **Document version history**
    -   Maintain older document versions
    -   View version history
    -   Restore previous versions
6.  **Security**
    -   JWT authentication
    -   Role-based authorization
    -   Tenant isolation
    -   Secure document access

These are planned features, not features that are already implemented.

------------------------------------------------------------------------

# PART 2 -- Understand the complete architecture

## 3. Technologies we will use

  Technology              Why we need it
  ----------------------- ------------------------------
  C#                      Backend programming language
  ASP.NET Core Web API    Creates backend APIs
  Entity Framework Core   Communicates with SQL Server
  SQL Server              Stores application data
  Angular                 Builds the frontend
  TypeScript              Angular programming language
  AWS S3                  Stores actual documents
  JWT                     Authenticates users
  Git/GitHub              Version control
  Swagger/Postman         Tests APIs

## 4. How the complete application works

Imagine Rahul logs into DocuVault.

1.  Angular sends a request to .NET.
2.  .NET checks whether Rahul is logged in.
3.  .NET identifies Rahul's organization.
4.  .NET checks whether Rahul has permission.
5.  .NET retrieves documents from SQL Server.
6.  .NET sends the result to Angular.
7.  Angular displays the documents.

The responsibilities are:

-   **Angular:** What the user sees.
-   **.NET:** What the application does.
-   **SQL Server:** Stores application data.
-   **AWS S3:** Stores actual files.

The overall flow:

``` text
Angular Frontend
       |
       | HTTP requests and responses (JSON)
       v
ASP.NET Core Web API
       |
       +--------------------+
       |                    |
       v                    v
   SQL Server             AWS S3
   Users                  Actual PDFs
   Folders                Word files
   Metadata               Excel files
   Permissions            Images
```

------------------------------------------------------------------------

# PART 3 -- Understand Clean Architecture

## 5. Why do we need four projects?

Putting the entire application in one project would mix API controllers,
SQL queries, AWS code, business logic and validation.

Clean Architecture separates responsibilities.

### DocuVault.API

The entry point of the application. It receives HTTP requests and
returns HTTP responses.

Contains:

-   Controllers
-   Middleware
-   Program.cs
-   Dependency injection configuration
-   Authentication configuration

### DocuVault.Application

Contains application operations and business use cases.

Contains:

-   Use cases
-   Services
-   Interfaces
-   DTOs
-   Validation

### DocuVault.Domain

Contains the core business concepts.

Contains:

-   Entities
-   Enums
-   Core business rules

### DocuVault.Infrastructure

Handles external systems and technical implementations.

Contains:

-   Entity Framework Core
-   AppDbContext
-   Repositories
-   SQL Server implementation
-   AWS S3 implementation

## 6. How should the projects communicate?

Expected project references:

  Project          Should reference
  ---------------- -----------------------------
  API              Application, Infrastructure
  Application      Domain
  Domain           Nothing
  Infrastructure   Application, Domain

Dependency flow:

``` text
DocuVault.API
   |       \
   v        v
Application  Infrastructure
   |          |       |
   v          v       v
 Domain     Application Domain
```

Important Clean Architecture rules:

-   Domain should not depend on any other project.
-   Application should not directly depend on Infrastructure.
-   Application defines interfaces.
-   Infrastructure implements those interfaces.

Example:

-   Application defines `IDocumentRepository`.
-   Infrastructure implements `DocumentRepository`.

This lets us change an implementation without changing business logic.

## 7. Final backend folder structure

Create folders gradually as features are implemented.

``` text
DocuVault
|
+-- DocuVault.API
|   +-- Controllers
|   |   +-- AuthController.cs
|   |   +-- TenantsController.cs
|   |   +-- FoldersController.cs
|   |   +-- DocumentsController.cs
|   +-- Middleware
|   +-- Program.cs
|   +-- appsettings.json
|
+-- DocuVault.Application
|   +-- Interfaces
|   |   +-- IDocumentRepository.cs
|   |   +-- IFileStorageService.cs
|   +-- DTOs
|   +-- Auth
|   +-- Tenants
|   +-- Folders
|   +-- Documents
|       +-- UploadDocument
|       +-- GetDocuments
|       +-- DeleteDocument
|       +-- DownloadDocument
|
+-- DocuVault.Domain
|   +-- Entities
|   |   +-- Tenant.cs
|   |   +-- User.cs
|   |   +-- TenantUser.cs
|   |   +-- Folder.cs
|   |   +-- Document.cs
|   |   +-- DocumentVersion.cs
|   +-- Enums
|
+-- DocuVault.Infrastructure
    +-- Persistence
    |   +-- AppDbContext.cs
    |   +-- Configurations
    +-- Repositories
    +-- Services
    +-- AWS
        +-- S3StorageService.cs
```

------------------------------------------------------------------------

# PART 4 -- Design the database

## 8. Database tables

We will use SQL Server.

### Tenants

A tenant represents one organization.

  Id   Name               CreatedAt
  ---- ------------------ -----------
  1    ABC Technologies   Date
  2    XYZ Technologies   Date

### Users

Stores employee information.

  Id   Name    Email
  ---- ------- ---------------
  1    Rahul   rahul@abc.com
  2    Priya   priya@abc.com
  3    Amit    amit@xyz.com

### TenantUsers

Connects users to organizations and stores their roles.

  Id   TenantId   UserId   Role
  ---- ---------- -------- --------
  1    1          1        Admin
  2    1          2        Editor
  3    2          3        Viewer

A user can potentially belong to multiple organizations. This is why the
membership table is useful.

### Folders

  Id   TenantId   Name       ParentFolderId
  ---- ---------- ---------- ----------------
  1    1          HR         NULL
  2    1          Finance    NULL
  3    1          Policies   1
  4    2          Projects   NULL

`ParentFolderId` allows nested folders. A NULL parent means the folder
is a root folder.

### Documents

  Id   TenantId   FolderId   FileName      S3Key
  ---- ---------- ---------- ------------- ----------------------
  1    1          1          Policy.pdf    tenant-1/policy.pdf
  2    1          2          Salary.xlsx   tenant-1/salary.xlsx
  3    2          4          Project.pdf   tenant-2/project.pdf

SQL Server stores document information, not the actual PDF or Word file.
AWS S3 stores the actual file.

### Additional tables

  Table                 Purpose
  --------------------- ------------------------------------------
  DocumentVersions      Previous versions of documents
  DocumentPermissions   Document-level permissions
  DocumentShares        Sharing documents
  AuditLogs             Records user activities
  RefreshTokens         Refresh authentication sessions, if used

## 9. Database relationships

``` text
Tenants 1 ----- many TenantUsers
Users   1 ----- many TenantUsers

Tenants 1 ----- many Folders
Tenants 1 ----- many Documents

Folders 1 ----- many Documents
Folders 1 ----- many child Folders

Users 1 ----- many Documents (UploadedBy)

Documents 1 ----- many DocumentVersions
```

Important database concepts:

-   **Primary Key:** Uniquely identifies a record.
-   **Foreign Key:** Connects two tables.
-   **One-to-Many:** One tenant can have many folders.
-   **Many-to-Many:** Users can belong to multiple tenants.
-   **Navigation Property:** Lets EF Core represent relationships.

------------------------------------------------------------------------

# PART 5 -- Build the backend step by step

## 10. Create the Domain entities

An entity is a C# class that represents something in our application.

Example: `DocuVault.Domain/Entities/Tenant.cs`

``` csharp
namespace DocuVault.Domain.Entities;

public class Tenant
{
    public int Id { get; set; }

    public string Name { get; set; } = string.Empty;

    public DateTime CreatedAt { get; set; }

    public ICollection<TenantUser> TenantUsers { get; set; }
        = new List<TenantUser>();

    public ICollection<Folder> Folders { get; set; }
        = new List<Folder>();

    public ICollection<Document> Documents { get; set; }
        = new List<Document>();
}
```

Explanation:

-   `Tenant` represents an organization.
-   `Id` is the unique identifier.
-   `Name` stores the organization name.
-   `CreatedAt` stores when the organization was created.
-   `TenantUsers`, `Folders` and `Documents` are navigation properties
    representing related records.

We will create the other entities with their appropriate relationships.

## 11. Create AppDbContext

Entity Framework Core is an ORM (Object Relational Mapper).

It maps:

-   C# classes to SQL tables.
-   C# objects to SQL rows.
-   C# properties to SQL columns.

Without EF Core, we might write:

``` sql
SELECT * FROM Tenants;
```

With EF Core:

``` csharp
var tenants = await _context.Tenants.ToListAsync();
```

Create `DocuVault.Infrastructure/Persistence/AppDbContext.cs`:

``` csharp
using Microsoft.EntityFrameworkCore;
using DocuVault.Domain.Entities;

namespace DocuVault.Infrastructure.Persistence;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options)
    {
    }

    public DbSet<Tenant> Tenants => Set<Tenant>();

    public DbSet<User> Users => Set<User>();

    public DbSet<TenantUser> TenantUsers => Set<TenantUser>();

    public DbSet<Folder> Folders => Set<Folder>();

    public DbSet<Document> Documents => Set<Document>();
}
```

### What is DbContext?

`DbContext` is a built-in Entity Framework Core class. It provides
functionality to connect to the database, retrieve records, insert
records, update records, delete records, track changes and save changes.

`DbContext` is the general database functionality provided by EF Core.
`AppDbContext` is our application's customized database context.

### What is DbSet?

A `DbSet` represents access to a set of entity records, typically
corresponding to a database table.

Examples:

``` csharp
// Retrieve all tenants
var tenants = await _context.Tenants.ToListAsync();

// Insert a tenant
await _context.Tenants.AddAsync(tenant);

// Save changes
await _context.SaveChangesAsync();
```

`AddAsync()` marks an entity for insertion. `SaveChangesAsync()` sends
the database changes to SQL Server.

### Understand the constructor

``` csharp
public AppDbContext(DbContextOptions<AppDbContext> options)
    : base(options)
{
}
```

`DbContextOptions` contains configuration information such as the
database provider and connection settings.

`: base(options)` passes those options to the parent `DbContext` class.

## 12. Configure the database connection

In `DocuVault.API/appsettings.json`:

``` json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER;Database=DocuVaultDb;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
```

Replace `YOUR_SERVER` with your SQL Server instance name.

Do not commit real production credentials or secrets to GitHub. The
example above is for local development and should be adjusted to the
actual SQL Server authentication and certificate setup.

## 13. Register AppDbContext

In `Program.cs`:

``` csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")
    )
);
```

`AddDbContext` registers the context with Dependency Injection. By
default, it uses a Scoped lifetime, so an HTTP request generally
receives its own context instance.

`UseSqlServer` tells EF Core to use SQL Server.

`GetConnectionString("DefaultConnection")` reads the named connection
string from configuration.

## 14. Understand migrations

A C# entity class does not automatically create a SQL Server table.

A migration tells EF Core about changes in the C# database model and
generates the database changes needed to apply them.

Install the EF Core CLI tool if needed:

``` bash
dotnet tool install --global dotnet-ef
```

Create the initial migration:

``` bash
dotnet ef migrations add InitialCreate --project DocuVault.Infrastructure --startup-project DocuVault.API --output-dir Persistence/Migrations
```

Apply it to the database:

``` bash
dotnet ef database update --project DocuVault.Infrastructure --startup-project DocuVault.API
```

Whenever we change the database model, we can create another migration.

## 15. Understand API development

API stands for Application Programming Interface. In our project, an API
allows Angular to communicate with .NET.

Example request:

``` http
GET /api/folders
```

Example response:

``` json
[
  {
    "id": 1,
    "name": "HR"
  },
  {
    "id": 2,
    "name": "Finance"
  }
]
```

### CRUD operations

  Operation   HTTP method   Meaning
  ----------- ------------- ---------------
  Create      POST          Add new data
  Read        GET           Retrieve data
  Update      PUT/PATCH     Modify data
  Delete      DELETE        Remove data

Initial API list:

  Method   Endpoint                Purpose
  -------- ----------------------- --------------------------
  POST     `/api/tenants`          Create organization
  GET      `/api/tenants`          Get organizations
  POST     `/api/folders`          Create folder
  GET      `/api/folders`          Get folders
  PUT      `/api/folders/{id}`     Rename folder
  DELETE   `/api/folders/{id}`     Delete folder
  POST     `/api/documents`        Create document metadata
  GET      `/api/documents`        Get documents
  DELETE   `/api/documents/{id}`   Delete document

### Controller, service/use case and repository

For a folder creation operation:

1.  Controller receives the HTTP request.
2.  Application use case executes the operation and business rules.
3.  Application calls a repository interface.
4.  Infrastructure repository performs database operations.
5.  AppDbContext communicates with SQL Server.

Example interface in Application:

``` csharp
public interface IFolderRepository
{
    Task<Folder?> GetByIdAsync(int id);

    Task AddAsync(Folder folder);

    Task SaveChangesAsync();
}
```

Example implementation in Infrastructure:

``` csharp
public class FolderRepository : IFolderRepository
{
    private readonly AppDbContext _context;

    public FolderRepository(AppDbContext context)
    {
        _context = context;
    }

    public async Task<Folder?> GetByIdAsync(int id)
    {
        return await _context.Folders.FindAsync(id);
    }

    public async Task AddAsync(Folder folder)
    {
        await _context.Folders.AddAsync(folder);
    }

    public async Task SaveChangesAsync()
    {
        await _context.SaveChangesAsync();
    }
}
```

Tenant filtering and authorization must be added before exposing real
document operations.

------------------------------------------------------------------------

# PART 6 -- Authentication and authorization

## 16. Authentication vs authorization

**Authentication = Who are you?**

Rahul enters his email and password. The backend checks whether his
credentials are valid.

**Authorization = What are you allowed to do?**

Rahul may be an Admin, Priya an Editor and Amit a Viewer.

Example permissions:

  Action           Admin   Editor   Viewer
  ---------------- ------- -------- --------
  View documents   Yes     Yes      Yes
  Upload           Yes     Yes      No
  Rename           Yes     Yes      No
  Download         Yes     Yes      Yes
  Delete           Yes     No       No
  Manage users     Yes     No       No

These rules must be enforced by the backend, not just by hiding buttons
in Angular.

## 17. JWT authentication

JWT stands for JSON Web Token.

Basic login flow:

1.  User enters email and password.
2.  Angular sends a login request to .NET.
3.  .NET validates credentials.
4.  .NET identifies the user's organization membership and role.
5.  .NET generates a signed JWT.
6.  Angular uses the access token when calling protected APIs.

Example request:

``` http
GET /api/documents
Authorization: Bearer YOUR_JWT_TOKEN
```

Illustrative JWT claims:

``` json
{
  "sub": "15",
  "tenantId": "1",
  "role": "Admin"
}
```

This is an example payload, not an actual token. The backend must issue
and validate signed tokens securely.

We will implement:

-   User registration
-   Login
-   Password hashing
-   JWT generation
-   JWT validation
-   Role-based authorization
-   Refresh token handling if needed

For production, use a secure token-handling design. Avoid casually
storing long-lived credentials in browser local storage.

------------------------------------------------------------------------

# PART 7 -- Implement multi-tenancy securely

## 18. Tenant isolation

Suppose Rahul belongs to ABC, whose tenant ID is 1. Amit belongs to XYZ,
whose tenant ID is 2.

A tenant-filtered query can look like:

``` csharp
var documents = await _context.Documents
    .Where(d => d.TenantId == currentTenantId)
    .ToListAsync();
```

The `currentTenantId` must come from the authenticated identity and
verified organization membership, not from an untrusted tenant ID
supplied by Angular.

We will build an abstraction:

``` csharp
public interface ICurrentUserService
{
    int UserId { get; }

    int TenantId { get; }

    string Role { get; }
}
```

The implementation will read validated claims and establish the active
tenant context.

Every sensitive operation must validate ownership:

-   Can this user access this folder?
-   Does this document belong to their tenant?
-   Can this user delete this document?
-   Is this user allowed to download this file?

Tenant isolation is not merely displaying different data. It prevents
one organization from accessing another organization's information.

EF Core global query filters can help prevent accidental cross-tenant
queries, but they are not a complete security boundary. Validate tenant
ownership and permissions for every operation.

------------------------------------------------------------------------

# PART 8 -- Integrate AWS S3

## 19. Why AWS S3?

SQL Server stores document information. AWS S3 stores the actual files.

Example SQL record:

``` text
Id: 101
FileName: EmployeePolicy.pdf
TenantId: 1
Size: 20 MB
S3Key: tenant-1/documents/101
```

The actual PDF is stored in S3.

## 20. Presigned URLs

A Presigned URL is a temporary URL that grants permission to perform a
specific operation on an S3 object.

### Upload through backend

``` text
Angular -> .NET API -> AWS S3
```

The backend receives and forwards the entire file.

### Direct upload using a Presigned URL

``` text
Angular -> .NET API
              |
              +-- Generates temporary upload URL

Angular -> AWS S3
              |
              +-- Uploads file directly
```

We will use the direct upload approach.

Benefits:

-   The backend does not need to transfer the entire file.
-   Less load on the API server.
-   More efficient file uploads.
-   AWS handles the actual file transfer.

### Complete upload flow

1.  User selects a PDF in Angular.
2.  Angular requests an upload URL from .NET.
3.  .NET checks the JWT, tenant, role, folder access and file rules.
4.  .NET generates a Presigned URL for a specific S3 object.
5.  Angular uploads directly to S3.
6.  Angular calls the backend to confirm the upload.
7.  Backend verifies the object and saves metadata in SQL Server.
8.  Angular displays the document.

Example S3 keys:

``` text
tenant-1/folder-15/employee-policy.pdf
tenant-2/folder-25/project-plan.pdf
```

An S3 prefix helps organize files, but it is not a security boundary.
The backend must validate tenant ownership before issuing upload or
download URLs.

We will configure:

-   Private S3 bucket
-   Block Public Access
-   IAM permissions
-   CORS for the Angular application
-   Presigned URL expiration
-   File type and size validation
-   S3 object ownership checks

## 21. Document versioning

Enable S3 Versioning on the bucket.

When a new version of an object is uploaded, S3 can retain older object
versions.

Our SQL database will track version information:

  DocumentId   Version   S3VersionId
  ------------ --------- -------------
  101          1         version-a
  101          2         version-b
  101          3         version-c

The application can display version history and allow users to restore
an older version.

Store the S3 `VersionId` in SQL Server when tracking individual
versions.

------------------------------------------------------------------------

# PART 9 -- Build the Angular frontend

## 22. Angular's responsibility

Angular displays the application and interacts with users.

When Rahul clicks Upload Document:

1.  Angular opens the file selector.
2.  Rahul selects a PDF.
3.  Angular calls the .NET upload API.
4.  Angular receives a Presigned URL.
5.  Angular uploads the file to AWS S3.
6.  Angular calls the confirmation API.
7.  Angular updates the document list.

## 23. Create the Angular project

Open a separate terminal in your DocuVault directory:

``` bash
ng new docuvault-ui
```

Choose routing and SCSS when prompted.

Then:

``` bash
cd docuvault-ui
ng serve
```

The application normally runs at:

``` text
http://localhost:4200
```

## 24. Angular folder structure

``` text
docuvault-ui
|
+-- src
    +-- app
        +-- core
        |   +-- services
        |   |   +-- auth.service.ts
        |   |   +-- api.service.ts
        |   +-- guards
        |   |   +-- auth.guard.ts
        |   +-- interceptors
        |       +-- auth.interceptor.ts
        |
        +-- features
        |   +-- auth
        |   |   +-- login
        |   |   +-- register
        |   +-- dashboard
        |   +-- folders
        |   +-- documents
        |   +-- users
        |
        +-- shared
        |   +-- components
        |   +-- pipes
        |
        +-- app.routes.ts
        +-- app.config.ts
```

### Components

A component represents part of the UI, such as:

-   LoginComponent
-   DashboardComponent
-   DocumentsComponent
-   FoldersComponent

A component generally has:

  File      Responsibility
  --------- -----------------
  `.ts`     Component logic
  `.html`   UI structure
  `.scss`   Styling

### Services

Services contain reusable functionality.

For example, `document.service.ts` can contain:

``` typescript
getDocuments()
uploadDocument()
deleteDocument()
downloadDocument()
```

Instead of writing the same HTTP request in multiple components, write
it once in a service and reuse it.

### Routing

Routing allows users to navigate between pages:

``` text
/login
/dashboard
/documents
/folders
/users
```

### Route guards

A route guard checks whether a user can navigate to a particular page.

An unauthenticated user should not access `/dashboard`.

However, route guards are only a frontend convenience. The backend must
still protect every API.

### HTTP interceptors

An interceptor can attach the access token to outgoing API requests.

### HttpClient

Angular's HttpClient communicates with .NET APIs.

Example:

``` typescript
getDocuments() {
  return this.http.get<Document[]>('/api/documents');
}
```

------------------------------------------------------------------------

# PART 10 -- Connect Angular with .NET

## 25. Complete request-response flow

Suppose Rahul opens the Documents page.

Angular calls:

``` typescript
this.http.get<Document[]>('/api/documents');
```

.NET:

1.  Validates the access token.
2.  Identifies the user.
3.  Identifies the active tenant.
4.  Checks document access.
5.  Retrieves records from SQL Server.
6.  Returns JSON.

Example response:

``` json
[
  {
    "id": 101,
    "fileName": "EmployeePolicy.pdf",
    "size": 204800
  },
  {
    "id": 102,
    "fileName": "SalaryReport.xlsx",
    "size": 102400
  }
]
```

Angular receives the response and displays the documents.

This is full-stack development: connecting frontend, backend and
database to create one working feature.

------------------------------------------------------------------------

# PART 11 -- Additional advanced features

## 26. Search and filtering

Users should be able to search:

-   By document name
-   By file type
-   By upload date
-   By folder

Filtering should be implemented on the backend so users do not have to
download every document just to search.

## 27. Document sharing

Suppose Rahul wants to share `EmployeePolicy.pdf` with Priya.

We will create a sharing feature that allows an authorized user to
assign permissions.

Example:

  User    Permission
  ------- ------------
  Rahul   Owner
  Priya   View
  Amit    Edit

Permissions must be enforced by the API.

## 28. Audit logs

Audit logs record who performed which operation.

Example:

  User    Action       Document        Date
  ------- ------------ --------------- ------
  Rahul   Uploaded     Policy.pdf      Date
  Priya   Downloaded   Policy.pdf      Date
  Rahul   Deleted      OldPolicy.pdf   Date

## 29. PDF preview

Users should be able to preview PDFs in the browser.

We will generate a temporary authorized download URL and display the
document using an Angular PDF viewer or browser-supported PDF rendering.

## 30. Upload progress

For a large upload, Angular can show progress using HTTP upload progress
events.

Example:

``` text
Uploading EmployeePolicy.pdf

████████████░░░░ 75%
```

------------------------------------------------------------------------

# PART 12 -- Testing and deployment

## 31. Testing tools

  Tool                           What we test
  ------------------------------ -------------------------------
  Swagger                        Backend API endpoints
  Postman                        Request and response behavior
  SQL Server Management Studio   Database records
  Browser Developer Tools        Angular requests and errors
  xUnit                          Backend unit tests
  Integration tests              Database/API interactions

Important test cases:

1.  Admin can upload documents.
2.  Viewer cannot upload documents.
3.  ABC cannot access XYZ documents.
4.  An unauthenticated user cannot access protected APIs.
5.  A user cannot download a document from another tenant.
6.  Invalid file types are rejected.
7.  Deleted documents are not accessible.
8.  Document version restoration works correctly.

## 32. Deployment architecture

A possible AWS architecture:

``` text
User's Browser
      |
      v
AWS S3 + CloudFront
(Angular frontend)
      |
      v
ASP.NET Core Web API
(AWS App Runner or another suitable compute service)
      |
      +--------------------+
      |                    |
      v                    v
SQL Server               AWS S3
Database                 Document storage
```

We can also add:

-   GitHub Actions for CI/CD
-   AWS IAM for permissions
-   AWS CloudWatch for logs
-   Environment-specific configurations
-   HTTPS and secure domain configuration

Deployment comes after the application works locally.

------------------------------------------------------------------------

# PART 13 -- Complete development roadmap

Build the project in this order.

## Milestone 1 -- Project setup

-   Understand four projects.
-   Configure project references.
-   Understand Dependency Injection.
-   Configure SQL Server.

## Milestone 2 -- Database and entities

-   Create Tenant, User and TenantUser.
-   Create Folder and Document.
-   Configure relationships.
-   Create migrations.

## Milestone 3 -- Basic backend APIs

-   Create tenant APIs.
-   Create folder APIs.
-   Create document metadata APIs.
-   Implement services and repositories.
-   Test with Swagger.

## Milestone 4 -- Authentication

-   Registration and login.
-   Password hashing.
-   JWT authentication.
-   Role-based authorization.

## Milestone 5 -- Multi-tenancy

-   Current user and tenant service.
-   Tenant isolation.
-   Secure database queries.
-   Cross-tenant security testing.

## Milestone 6 -- Angular

-   Login and registration.
-   Dashboard.
-   Folder management.
-   Document listing.
-   API integration.

## Milestone 7 -- AWS integration

-   Create S3 bucket.
-   Configure IAM.
-   Generate Presigned URLs.
-   Upload and download documents.

## Milestone 8 -- Advanced features

-   Versioning.
-   Sharing.
-   Search.
-   Audit logs.
-   PDF preview.

## Milestone 9 -- Testing and deployment

-   Unit and integration testing.
-   Security testing.
-   Docker (optional).
-   AWS deployment.
-   CI/CD.

------------------------------------------------------------------------

# PART 14 -- How to learn while developing

For every feature, follow this process:

1.  Understand the concept.
2.  Understand why we need it.
3.  Create the required classes.
4.  Write the code.
5.  Run the application.
6.  Test the API using Swagger.
7.  Check the database.
8.  Connect it with Angular.
9.  Understand the complete request flow.

For example, when implementing a Folder API, be able to explain:

-   What is a Controller?
-   What is a Service?
-   Why do we need an Interface?
-   What is Dependency Injection?
-   How does EF Core insert data?
-   What is `async` and `await`?
-   What does `SaveChangesAsync()` do?
-   How does Angular call this API?

These concepts will help with interviews as well as development.

## Suggested 30-day learning schedule

Assuming approximately 1--2 hours daily:

  Days     Learning and development
  -------- -----------------------------------------------
  1--3     Solution architecture, project references, DI
  4--6     Entities, relationships, EF Core
  7--9     SQL Server, migrations, database
  10--12   Controllers, services, repositories
  13--15   CRUD APIs and Swagger
  16--19   Authentication and JWT
  20--21   Roles and tenant isolation
  22--25   Angular frontend and API integration
  26--28   AWS S3 and document uploads
  29--30   Testing and bug fixing

This is an initial learning schedule, not a promise that every
production-level feature will be finished in 30 days.

------------------------------------------------------------------------

# PART 15 -- Review of the actual backend files shared

The existing solution contains four projects:

1.  `DocuVault.API`
2.  `DocuVault.Application`
3.  `DocuVault.Domain`
4.  `DocuVault.Infrastructure`

The project references are correctly structured.

## 33. Current Program.cs

The shared version was:

``` csharp
using Microsoft.EntityFrameworkCore;
using DocuVault.Infrastructure.Persistance;

var builder = WebApplication.CreateBuilder(args);

// Register AppDbContext with SQL Server
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")
    )
);

var app = builder.Build();

app.Run();
```

### What is WebApplication.CreateBuilder?

``` csharp
var builder = WebApplication.CreateBuilder(args);
```

This creates the application builder. We use it to configure:

-   Database connections
-   Dependency Injection
-   Authentication
-   Authorization
-   Controllers
-   Configuration settings

The application has not started accepting requests yet.

### What is AddDbContext?

``` csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")
    )
);
```

This registers AppDbContext in the Dependency Injection container.

Suppose we have:

``` csharp
public class TenantService
{
    private readonly AppDbContext _context;

    public TenantService(AppDbContext context)
    {
        _context = context;
    }
}
```

We do not manually create the context. .NET provides it through the
constructor because we registered it.

`AddDbContext` uses a Scoped lifetime by default. An HTTP request
generally gets its own context instance, which is disposed of after the
request ends.

### What is UseSqlServer?

It tells Entity Framework Core which database provider we want to use.

### What is GetConnectionString?

It retrieves the named connection string from `appsettings.json`.

Example local-development configuration:

``` json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=YOUR_SERVER;Database=DocuVaultDb;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
```

Replace `YOUR_SERVER` with the actual SQL Server instance name. Do not
commit production credentials or secrets to GitHub.

### What is builder.Build()?

It builds the application using the services and configuration
registered earlier.

### What is app.Run()?

It starts the application and begins listening for HTTP requests.

The original Program.cs did not register or map controllers.

## 34. Improved Program.cs

Use this version when the project is configured for controller-based
APIs and OpenAPI:

``` csharp
using Microsoft.EntityFrameworkCore;
using DocuVault.Infrastructure.Persistence;

var builder = WebApplication.CreateBuilder(args);

// 1. Register Controllers
builder.Services.AddControllers();

// 2. Register API documentation
builder.Services.AddOpenApi();

// 3. Register AppDbContext with SQL Server
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("DefaultConnection")
    )
);

var app = builder.Build();

// 4. Configure HTTP request pipeline
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}

// 5. Map controller endpoints
app.MapControllers();

app.Run();
```

`AddControllers()` tells ASP.NET Core that the application uses
controllers.

`MapControllers()` makes controller routes available to HTTP requests.

`AddOpenApi()` and `MapOpenApi()` expose an OpenAPI document. They do
not automatically provide the traditional Swagger UI webpage.

## 35. Review of AppDbContext.cs

The shared code was:

``` csharp
using DocuVault.Domain.Entities;
using Microsoft.EntityFrameworkCore;
using System;
using System.Collections.Generic;
using System.Reflection.Metadata;
using System.Text;

namespace DocuVault.Infrastructure.Persistance
{
    public class AppDbContext : DbContext
    {
        public AppDbContext(DbContextOptions<AppDbContext> options)
            : base(options)
        {
        }

        public DbSet<Tenant> Tenants => Set<Tenant>();

        public DbSet<User> Users => Set<User>();

        public DbSet<TenantUser> TenantUsers => Set<TenantUser>();

        public DbSet<Folder> Folders => Set<Folder>();

        public DbSet<Document> Documents => Set<Document>();
    }
}
```

### Why inherit DbContext?

``` csharp
public class AppDbContext : DbContext
```

`DbContext` is a built-in Entity Framework Core class.

It provides functionality to:

-   Connect to the database.
-   Retrieve records.
-   Insert records.
-   Update records.
-   Delete records.
-   Track changes to entities.
-   Save changes to the database.

`DbContext` is the general database functionality provided by EF Core.
`AppDbContext` is our application's customized database context.

### Understand the constructor

``` csharp
public AppDbContext(DbContextOptions<AppDbContext> options)
    : base(options)
{
}
```

`DbContextOptions` contains configuration information about how the
database context should work, including the database provider and
connection settings.

`: base(options)` passes those options to the parent `DbContext` class.

### Understand DbSet

``` csharp
public DbSet<Tenant> Tenants => Set<Tenant>();
```

A DbSet represents access to Tenant records.

The expression-bodied property can also be written as:

``` csharp
public DbSet<Tenant> Tenants
{
    get
    {
        return Set<Tenant>();
    }
}
```

Example operations:

``` csharp
// Retrieve all tenants
var tenants = await _context.Tenants.ToListAsync();

// Insert a tenant
await _context.Tenants.AddAsync(tenant);

// Save changes
await _context.SaveChangesAsync();
```

EF Core is an ORM (Object Relational Mapper). It maps:

-   C# classes to SQL tables.
-   C# objects to SQL rows.
-   C# properties to SQL columns.

### Clean up the imports

These imports were unnecessary in the shared AppDbContext file:

``` csharp
using System;
using System.Collections.Generic;
using System.Reflection.Metadata;
using System.Text;
```

With implicit usings enabled, common namespaces are already available.
Keep only the imports needed by the file.

## 36. Correct the Persistence spelling

The shared code used:

`Persistance`

The correct spelling is:

`Persistence`

Rename the folder:

``` text
DocuVault.Infrastructure/Persistance
```

to:

``` text
DocuVault.Infrastructure/Persistence
```

Update the namespace in AppDbContext.cs and the using statement in
Program.cs.

Corrected AppDbContext.cs:

``` csharp
using DocuVault.Domain.Entities;
using Microsoft.EntityFrameworkCore;

namespace DocuVault.Infrastructure.Persistence;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options)
    {
    }

    public DbSet<Tenant> Tenants => Set<Tenant>();

    public DbSet<User> Users => Set<User>();

    public DbSet<TenantUser> TenantUsers => Set<TenantUser>();

    public DbSet<Folder> Folders => Set<Folder>();

    public DbSet<Document> Documents => Set<Document>();
}
```

## 37. Review of the four project files

### API.csproj

The API project targets `net10.0`, enables nullable reference types and
implicit usings, and references Application and Infrastructure.

``` xml
<ItemGroup>
  <ProjectReference Include="..\DocuVault.Application\DocuVault.Application.csproj" />
  <ProjectReference Include="..\DocuVault.Infrastructure\DocuVault.Infrastructure.csproj" />
</ItemGroup>
```

This is correct.

API needs Application for use cases and Infrastructure for registrations
such as AppDbContext and repository implementations.

### Application.csproj

References Domain:

``` xml
<ItemGroup>
  <ProjectReference Include="..\DocuVault.Domain\DocuVault.Domain.csproj" />
</ItemGroup>
```

This is correct. Application needs Domain entities and business
concepts.

### Domain.csproj

Has no external project references. This is correct because Domain
should remain independent.

### Infrastructure.csproj

References Application and Domain:

``` xml
<ItemGroup>
  <ProjectReference Include="..\DocuVault.Application\DocuVault.Application.csproj" />
  <ProjectReference Include="..\DocuVault.Domain\DocuVault.Domain.csproj" />
</ItemGroup>
```

This is correct. Infrastructure needs Application interfaces to
implement and Domain entities to persist.

The shared Infrastructure project also has:

``` xml
<PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="10.0.0" />
<PackageReference Include="System.Security.Cryptography.Pkcs" Version="10.0.14" />
```

Keep the existing packages for now. We can check whether the Pkcs
package is needed when implementing document security.

### Add EF Core Design package

For EF Core migrations, install the Design package in Infrastructure:

``` bash
dotnet add DocuVault.Infrastructure package Microsoft.EntityFrameworkCore.Design --version 10.0.0
```

This keeps it aligned with the existing EF Core SQL Server provider
version 10.0.0.

------------------------------------------------------------------------

# PART 16 -- Current implementation checklist and next steps

## 38. Current progress

  Task                                      Status
  ----------------------------------------- -------------------
  Four .NET projects created                Completed
  Project references configured             Completed
  EF Core SQL Server package installed      Completed
  AppDbContext created                      Completed
  Database registration in Program.cs       Completed
  Controllers and OpenAPI configured        Pending
  Five entity classes created               Not yet confirmed
  SQL Server connection string configured   Not yet confirmed
  Initial database migration created        Pending
  Database created in SQL Server            Pending

## 39. Next practical task

Before moving to API development, complete the database foundation.

### Step 1: Rename Persistence

Rename `Persistance` to `Persistence` and update namespaces.

### Step 2: Update Program.cs

Use the improved version with controller and OpenAPI registration.

### Step 3: Install EF Core Design

``` bash
dotnet add DocuVault.Infrastructure package Microsoft.EntityFrameworkCore.Design --version 10.0.0
```

### Step 4: Create the five entity classes

``` text
DocuVault.Domain
    +-- Entities
        +-- Tenant.cs
        +-- User.cs
        +-- TenantUser.cs
        +-- Folder.cs
        +-- Document.cs
```

### Step 5: Configure SQL Server

Add the `DefaultConnection` connection string to `appsettings.json`.

### Step 6: Restore and build

From the solution directory:

``` bash
dotnet restore
dotnet build
```

These commands do different things:

-   `dotnet restore` restores required NuGet packages.
-   `dotnet build` compiles the projects and checks for errors.
-   `dotnet ef migrations add` creates a migration.
-   `dotnet ef database update` applies the migration to SQL Server.

## 40. What comes next?

After the entities are created, we will learn:

1.  Entity Framework Core relationships.
2.  One-to-Many relationships.
3.  Many-to-Many relationships.
4.  Foreign Keys.
5.  Navigation Properties.
6.  Fluent API configurations.
7.  Initial database migration.
8.  Creating the database in SQL Server.

Then we will build the first CRUD APIs.

## Final development principle

**The goal is not simply to finish DocuVault. The goal is to understand
and independently explain how the entire application works.**

For every feature, understand the concept, write the code, run it, test
it, inspect the database and trace the request from Angular through .NET
to SQL Server or AWS.

Build one feature at a time. Do not move to the next feature until you
understand the current one.

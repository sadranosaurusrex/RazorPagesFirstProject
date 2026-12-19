# RazorPagesFirstProject

A learning ASP.NET Core 8 Razor Pages web app featuring Entity Framework Core and SQL Server CRUD scaffolding.

![C#](https://img.shields.io/badge/C%23-512BD4?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Razor%20Pages-512BD4?logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-8.0.22-512BD4)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-CC2927?logo=microsoftsqlserver&logoColor=white)

---

## English

### Overview

`RazorPagesFirstProject` is a hands-on learning project built with **ASP.NET Core 8 Razor Pages** (`net8.0`). It demonstrates configuring a database context (`RazorPagesContext`) with **Entity Framework Core** and **SQL Server**, defining a `Form` entity model, and using Visual Studio scaffolding to generate full CRUD pages (`Index`, `Create`, `Details`, `Edit`, `Delete`).

### Features

- **Scaffolded CRUD Pages (`/Forms`):** Full create, read, update, and delete workflow for `Form` records (`Id`, `firstName`, `lastName`, `age`, `job`).
- **EF Core + SQL Server Integration:** Registered via `builder.Services.AddDbContext<RazorPagesContext>` in `Program.cs` using the `RazorPagesContext` connection string.
- **Standard Razor Pages Layout:** Includes `Index`, `Privacy`, `Error`, shared `_Layout.cshtml`, and client-side validation scripts partial.

### Project Structure

```text
RazorPagesFirstProject/
├── RazorPages.sln
└── RazorPages/
    ├── Data/
    │   └── RazorPagesContext.cs        # EF Core DbContext (DbSet<Form>)
    ├── Models/
    │   └── Form.cs                     # Entity model (Id, firstName, age, lastName, job)
    ├── Pages/
    │   ├── Forms/                      # Scaffolded CRUD pages
    │   │   ├── Create.cshtml(.cs)
    │   │   ├── Delete.cshtml(.cs)
    │   │   ├── Details.cshtml(.cs)
    │   │   ├── Edit.cshtml(.cs)
    │   │   └── Index.cshtml(.cs)
    │   ├── Shared/                     # _Layout, _ValidationScriptsPartial
    │   ├── Index.cshtml(.cs)
    │   ├── Privacy.cshtml(.cs)
    │   ├── Error.cshtml(.cs)
    │   └── sadra.cshtml(.cs)           # Excluded from build in RazorPages.csproj
    ├── Properties/
    │   ├── launchSettings.json
    │   └── serviceDependencies*.json
    ├── wwwroot/                        # Static CSS, JS, favicon
    ├── Program.cs                      # DI & middleware pipeline
    ├── RazorPages.csproj               # Targets net8.0 + EF Core 8.0.22
    └── appsettings*.json
```

> **Note:** `Pages/sadra.cshtml` and `Pages/sadra.cshtml.cs` exist in the repository but are explicitly removed from compilation/content in `RazorPages/RazorPages.csproj`.

### Tech Stack

- **Framework:** ASP.NET Core 8.0 Razor Pages (`net8.0`, nullable & implicit usings enabled)
- **ORM / Database:** Entity Framework Core (`Microsoft.EntityFrameworkCore.SqlServer` `8.0.22`), SQL Server
- **Tooling:** `Microsoft.EntityFrameworkCore.Tools` `8.0.22`, `Microsoft.VisualStudio.Web.CodeGeneration.Design` `8.0.22`
- **Frontend:** Razor (`.cshtml`), HTML, CSS, JavaScript

### Prerequisites & Getting Started

#### Prerequisites

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- A reachable SQL Server instance (e.g., LocalDB, SQL Server Express, or SQL Server in Docker)

#### Setup & Run

```bash
git clone https://github.com/sadranosaurusrex/RazorPagesFirstProject.git
cd RazorPagesFirstProject

# Restore NuGet packages
dotnet restore RazorPages.sln
```

Make sure a valid SQL Server connection string named `RazorPagesContext` is configured in `RazorPages/appsettings.json` (or via user secrets / environment variables), otherwise `Program.cs` throws `InvalidOperationException("Connection string 'RazorPagesContext' not found.")`.

Because no `Migrations/` folder is committed in the repository, create and apply an initial migration if the database schema does not yet exist:

```bash
# Optional: create & apply EF Core migration (requires dotnet-ef tool)
dotnet ef migrations add InitialCreate --project RazorPages
dotnet ef database update --project RazorPages

# Run the application
dotnet run --project RazorPages
```

Open the local URL printed in the terminal (check `RazorPages/Properties/launchSettings.json` for configured ports) and navigate to `/Forms` to use the CRUD pages.

### License

No license file is currently specified in this repository.

---

<p align="center">
  Created by <a href="https://github.com/sadranosaurusrex">@sadranosaurusrex</a>
</p>

# RazorPagesFirstProject

A learning ASP.NET Core 8 Razor Pages web app featuring Entity Framework Core and SQL Server CRUD scaffolding.
پروژه آموزشی ASP.NET Core 8 Razor Pages با عملیات CRUD مبتنی بر Entity Framework Core و SQL Server.

![C#](https://img.shields.io/badge/C%23-512BD4?logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-Razor%20Pages-512BD4?logo=dotnet&logoColor=white)
![EF Core](https://img.shields.io/badge/EF%20Core-8.0.22-512BD4)
![SQL Server](https://img.shields.io/badge/SQL%20Server-Database-CC2927?logo=microsoftsqlserver&logoColor=white)

[English](#english) · [فارسی](#persian)

---

<a id="english"></a>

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

<a id="persian"></a>

<div dir="rtl">

## فارسی

### معرفی پروژه

`RazorPagesFirstProject` یک پروژه آموزشی مبتنی بر **ASP.NET Core 8 Razor Pages** (`net8.0`) است. در این پروژه پیکربندی `DbContext` (`RazorPagesContext`) با **Entity Framework Core** و **SQL Server**، تعریف مدل `Form` و تولید خودکار صفحات CRUD (`Index`، `Create`، `Details`، `Edit`، `Delete`) با ابزار Scaffolding پیاده‌سازی شده است.

### ویژگی‌ها

- **صفحات CRUD در مسیر `/Forms`:** امکان ایجاد، مشاهده، ویرایش و حذف رکوردهای `Form` شامل فیلدهای `Id`، `firstName`، `lastName`، `age` و `job`.
- **اتصال به SQL Server با EF Core:** ثبت‌شده در `Program.cs` از طریق `builder.Services.AddDbContext<RazorPagesContext>` با رشته اتصال `RazorPagesContext`.
- **ساختار استاندارد Razor Pages:** شامل صفحات `Index`، `Privacy`، `Error`، قالب مشترک `_Layout.cshtml` و اسکریپت‌های اعتبارسنجی سمت کلاینت.

### ساختار پروژه

<div dir="ltr">

```text
RazorPagesFirstProject/
├── RazorPages.sln
└── RazorPages/
    ├── Data/
    │   └── RazorPagesContext.cs        # EF Core DbContext (DbSet<Form>)
    ├── Models/
    │   └── Form.cs                     # مدل داده (Id, firstName, age, lastName, job)
    ├── Pages/
    │   ├── Forms/                      # صفحات CRUD ساخته‌شده با Scaffolding
    │   │   ├── Create.cshtml(.cs)
    │   │   ├── Delete.cshtml(.cs)
    │   │   ├── Details.cshtml(.cs)
    │   │   ├── Edit.cshtml(.cs)
    │   │   └── Index.cshtml(.cs)
    │   ├── Shared/                     # _Layout و _ValidationScriptsPartial
    │   ├── Index.cshtml(.cs)
    │   ├── Privacy.cshtml(.cs)
    │   ├── Error.cshtml(.cs)
    │   └── sadra.cshtml(.cs)           # از کامپایل در RazorPages.csproj خارج شده است
    ├── Properties/
    │   ├── launchSettings.json
    │   └── serviceDependencies*.json
    ├── wwwroot/                        # فایل‌های استاتیک CSS، JS و favicon
    ├── Program.cs                      # پیکربندی DI و پایپ‌لاین Middleware
    ├── RazorPages.csproj               # هدف‌گذاری net8.0 و EF Core 8.0.22
    └── appsettings*.json
```

</div>

> **نکته:** فایل‌های `Pages/sadra.cshtml` و `Pages/sadra.cshtml.cs` در مخزن وجود دارند اما در فایل `RazorPages/RazorPages.csproj` از فرآیند بیلد و محتوا خارج شده‌اند.

### پشته فناوری

- **فریمورک:** ASP.NET Core 8.0 Razor Pages (`net8.0` با فعال بودن Nullable و ImplicitUsings)
- **ORM و پایگاه داده:** Entity Framework Core (`Microsoft.EntityFrameworkCore.SqlServer` نسخه `8.0.22`) و SQL Server
- **ابزارها:** `Microsoft.EntityFrameworkCore.Tools` نسخه `8.0.22` و `Microsoft.VisualStudio.Web.CodeGeneration.Design` نسخه `8.0.22`
- **فرانت‌اند:** Razor (`.cshtml`)، HTML، CSS و JavaScript

### پیش‌نیازها و شروع به کار

#### پیش‌نیازها

- [SDK نسخه .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0)
- دسترسی به یک نمونه SQL Server (مانند LocalDB، SQL Server Express یا کانتینر Docker)

#### راه‌اندازی و اجرا

<div dir="ltr">

```bash
git clone https://github.com/sadranosaurusrex/RazorPagesFirstProject.git
cd RazorPagesFirstProject

# بازیابی پکیج‌های NuGet
dotnet restore RazorPages.sln
```

</div>

مطمئن شوید رشته اتصال معتبر SQL Server با نام `RazorPagesContext` در `RazorPages/appsettings.json` (یا از طریق User Secrets / متغیرهای محیطی) تنظیم شده است؛ در غیر این صورت `Program.cs` خطای `InvalidOperationException` برمی‌گرداند.

از آنجا که پوشه `Migrations/` در مخزن ثبت نشده است، در صورت نبودن ساختار جدول در پایگاه داده ابتدا مایگریشن را ایجاد و اعمال کنید:

<div dir="ltr">

```bash
# اختیاری: ایجاد و اعمال مایگریشن EF Core (نیازمند ابزار dotnet-ef)
dotnet ef migrations add InitialCreate --project RazorPages
dotnet ef database update --project RazorPages

# اجرای پروژه
dotnet run --project RazorPages
```

</div>

سپس آدرس محلی نمایش‌داده‌شده در ترمینال را باز کرده (پورت‌های پیکربندی‌شده در `RazorPages/Properties/launchSettings.json` قرار دارند) و برای کار با صفحات CRUD به مسیر `/Forms` بروید.

### مجوز

در حال حاضر فایل مجوزی (License) برای این مخزن تعیین نشده است.

</div>

---

<p align="center">
  Created by <a href="https://github.com/sadranosaurusrex">@sadranosaurusrex</a>
</p>

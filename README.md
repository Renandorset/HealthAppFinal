# HealthApp

A clinic management system built with ASP.NET Core and Razor Pages. Patients, doctors and admins each sign in to their own area. Built as a group college project with [BaarbCampos](https://github.com/BaarbCampos).

[Watch the video demo](https://drive.google.com/file/d/1ptqHvKflwE26hEsNvVbiPSeFKcpoSsq4/view?usp=drive_link)

## What it does

- **Patients** search for doctors by name, specialty or city, and create, edit and cancel appointments.
- **Doctors** approve or reject pending appointments and issue, edit and view prescriptions.
- **Admins** can open every area and see which patients are linked to which doctors.

Access is controlled by role, using ASP.NET Core Identity and authorization policies. On first run the app fills the database with sample doctors, appointments, prescriptions and feedback.

## Tech stack

- C#, ASP.NET Core (.NET 9), Razor Pages
- Entity Framework Core with SQL Server
- ASP.NET Core Identity
- Bootstrap and jQuery
- Bogus, for sample data

## Project structure

| Folder | Contents |
| --- | --- |
| `HealthApp.Razor` | Web app: pages, data models, migrations and sample data |
| `HealthApp.Domain` | Shared domain model |
| `HealthApp.Tests` | xUnit test project, still a placeholder |

## Run it locally

You need the [.NET 9 SDK](https://dotnet.microsoft.com/download) and SQL Server LocalDB, which comes with Visual Studio on Windows.

```bash
git clone https://github.com/Renandorset/HealthAppFinal.git
cd HealthAppFinal
dotnet tool install --global dotnet-ef
dotnet ef database update --project HealthApp.Razor
dotnet run --project HealthApp.Razor
```

To use another SQL Server, change `DefaultConnection` in `HealthApp.Razor/appsettings.json`. The sample accounts for each role are in `HealthApp.Razor/Data/SeedData.cs`.

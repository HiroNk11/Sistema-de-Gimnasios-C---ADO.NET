# Body Sport Gym

[English](README.en.md) · [Español](README.md)

A C#/Windows Forms/ADO.NET gym management system backed by SQL Server. It manages members, instructors, activities, session planning, memberships, payments, reservations, waiting lists and attendance.

The weekly calendar shows session participants; the home dashboard exposes operational indicators and outstanding balances. See the [monitoring guide](GUIA_MONITOREO.md).

## Functional walkthrough

1. Register a member and assign a membership.
2. Record payment and inspect outstanding balances.
3. Plan an activity session with an instructor and timeslot.
4. Reserve a place, inspect participants and record attendance.

The [test dataset](Database/Demo/LEEME.md) explores these flows separately from normal operations.

## Requirements and first startup

Windows, Visual Studio with .NET desktop development and .NET Framework 4.7.2 tools, and SQL Server/LocalDB. Restore `CapaIU.sln` NuGet packages in Visual Studio; packages and binaries are not stored in Git.

From the repository root in PowerShell, after restore:

```powershell
.\Compilar.ps1
.\Database\InstalarOActualizar.ps1 -Base DatabaseGym_Mejorado
.\Database\ConfigurarAdministrador.ps1 -Usuario administrador -Correo administrador@example.invalid
```

The administrator script privately prompts for your own 15–128-character password. There is no default password. Installation creates a new database, refuses to overwrite an existing one and does not import personal data from the original installation.

Activate the limited account-administration profile before creating Reception accounts:

```powershell
.\Database\ConfigurarPerfil.ps1 -Usuario administrador -Perfil Administracion
& '.\CapaIU\bin\Release\Sistema Body Sport Demo.exe'
```

This applies `004_perfiles.sql` and replaces the named account's previous permissions. Before migration, the installation account has the legacy technical profile. Accounts created through the form must change their initial password.

## Profiles

| Profile | Capabilities |
| --- | --- |
| Account administration | Create users with a fixed profile |
| Reception | Members, instructors, activities, schedules, memberships, payments, reservations and attendance |

Both can change their own password. New profiles do not grant physical member/instructor deletion, arbitrary permission management or backup/restore. Legacy permissions require an explicit migration: [activation and rules](PERFILES_Y_MULTIUSUARIO.md).

## Test data

```powershell
.\Database\Demo\PrepararPruebas.ps1
.\Database\Demo\ComprobarPruebas.ps1
```

The separate `DatabaseGym_Pruebas` database contains 150 sample members and membership/payment/reservation scenarios. It prompts for a private `demo` password and does not reset existing data. See the [guide](Database/Demo/LEEME.md) and [24 use cases](Database/Demo/PlanDePruebas.csv).

## Structure and configuration

- `CapaIU`: forms, controls and presentation.
- `CapaAplicacion`: business rules and authorization.
- `CapaDominio`: domain entities/contracts.
- `CapaRepositorio`: ADO.NET persistence and transactions.
- `CapaServicios`: authentication, permissions and shared services.
- `CapaInterfaces.INTERFACES`: shared abstractions.
- `Database`: schema, migrations and installation; `Tests`: regressions.

Default connections use Windows integrated authentication and LocalDB. Override with `GYM_CONNECTION_STRING` or executable setting `cadena_conexion`. The LocalDB `Encrypt=False` exception does not apply to shared servers: use encryption and a valid certificate remotely.

Email is optional for daily work. Recovery requires `GYM_SMTP_USER`, `GYM_SMTP_PASSWORD` and optionally `GYM_SMTP_HOST`, outside tracked files or shared commands.

## Documentation and checks

The [PDF user manual](CapaIU/Documentacion/ManualUsuario.pdf) opens with F1. Desktop path examples refer to a local installation; substitute your checkout path. Also see [planning](GUIA_PLANIFICACION.md), [search forms](GUIA_BUSCADORES.md), [design/patterns](MEJORAS_PATRONES.md) and the [editable manual](docs/ManualUsuario.md). Detailed manuals retain their source language.

```powershell
powershell.exe -NoProfile -File .\Tests\ProbarPerfiles.ps1
powershell.exe -NoProfile -File .\Tests\ProbarInterfaz.ps1
powershell.exe -NoProfile -File .\Tests\ProbarPlanificacion.ps1
powershell.exe -NoProfile -File .\Tests\ProbarPatrones.ps1
powershell.exe -NoProfile -File .\Tests\ProbarBitacora.ps1
powershell.exe -NoProfile -File .\Tests\ProbarMonitoreo.ps1
```

These checks do not certify SQL installation or concurrent workstations. Multiple computers need a central database and separate validation of access, concurrent transactions and backups. Payment voiding and shared deployment need further design.

## Security and privacy

iTextSharp, BouncyCastle and System.Text.Json were updated; unused libraries and the PDF HTML parser were removed. Restore the PackageReference/`packages.lock.json` setup in Visual Studio; `packages.config` is no longer used.

See the [security audit](AUDITORIA-SEGURIDAD.md), [privacy/history review](AUDITORIA-PRIVACIDAD.md) and [private reporting policy](SECURITY.md). Remote SQL connections require a valid certificate.

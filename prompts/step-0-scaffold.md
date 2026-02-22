# Step 0: Solution Scaffold

Create the BistAnalyzer solution with all projects, references, and packages.
Execute ALL commands below sequentially. Do NOT ask for confirmation between steps.

## Phase 1: Solution & Projects

```bash
dotnet new sln -n BistAnalyzer

# Source projects
dotnet new classlib -n BistAnalyzer.Domain -o src/Domain
dotnet new classlib -n BistAnalyzer.Contracts -o src/Contracts
dotnet new classlib -n BistAnalyzer.Application -o src/Application
dotnet new classlib -n BistAnalyzer.Infrastructure -o src/Infrastructure
dotnet new web -n BistAnalyzer.API -o src/API
dotnet new blazorserver -n BistAnalyzer.Web -o src/Web

# Test projects
dotnet new xunit -n BistAnalyzer.Domain.Tests -o tests/Domain.Tests
dotnet new xunit -n BistAnalyzer.Application.Tests -o tests/Application.Tests

# Add all to solution
dotnet sln add src/Domain
dotnet sln add src/Contracts
dotnet sln add src/Application
dotnet sln add src/Infrastructure
dotnet sln add src/API
dotnet sln add src/Web
dotnet sln add tests/Domain.Tests
dotnet sln add tests/Application.Tests
```

## Phase 2: Project References (Dependency Rule)

```bash
# Application → Domain + Contracts
dotnet add src/Application reference src/Domain
dotnet add src/Application reference src/Contracts

# Infrastructure → Application (transitively gets Domain + Contracts)
dotnet add src/Infrastructure reference src/Application
dotnet add src/Infrastructure reference src/Contracts

# API → Application + Infrastructure + Contracts (Composition Root)
dotnet add src/API reference src/Application
dotnet add src/API reference src/Infrastructure
dotnet add src/API reference src/Contracts

# Web → Contracts ONLY (communicates with API via HTTP, uses shared DTOs)
dotnet add src/Web reference src/Contracts

# Test references
dotnet add tests/Domain.Tests reference src/Domain
dotnet add tests/Application.Tests reference src/Application
dotnet add tests/Application.Tests reference src/Domain
dotnet add tests/Application.Tests reference src/Contracts
```

## Phase 3: NuGet Packages

IMPORTANT: Do NOT add any packages to BistAnalyzer.Domain or BistAnalyzer.Contracts. They must have ZERO PackageReference items.

```bash
# Application — NO heavy framework packages, only lightweight abstractions
dotnet add src/Application package Microsoft.Extensions.Logging.Abstractions
dotnet add src/Application package Microsoft.Extensions.Caching.Abstractions

# Infrastructure
dotnet add src/Infrastructure package Microsoft.EntityFrameworkCore
dotnet add src/Infrastructure package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add src/Infrastructure package Microsoft.EntityFrameworkCore.Tools
dotnet add src/Infrastructure package Microsoft.EntityFrameworkCore.Design
dotnet add src/Infrastructure package Microsoft.Extensions.Http.Resilience
dotnet add src/Infrastructure package Microsoft.Extensions.Resilience
dotnet add src/Infrastructure package Microsoft.Extensions.Caching.StackExchangeRedis
dotnet add src/Infrastructure package Hangfire.Core
dotnet add src/Infrastructure package Hangfire.PostgreSql
dotnet add src/Infrastructure package Skender.Stock.Indicators
dotnet add src/Infrastructure package System.ServiceModel.Syndication
dotnet add src/Infrastructure package Microsoft.AspNetCore.SignalR.Core

# API
dotnet add src/API package Serilog.AspNetCore
dotnet add src/API package Serilog.Sinks.Console
dotnet add src/API package Serilog.Sinks.Seq
dotnet add src/API package Hangfire.AspNetCore
dotnet add src/API package Hangfire.PostgreSql
dotnet add src/API package Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore
dotnet add src/API package AspNetCore.HealthChecks.NpgSql
dotnet add src/API package AspNetCore.HealthChecks.Redis

# Web (Blazor Server)
dotnet add src/Web package Blazor-ApexCharts
dotnet add src/Web package Microsoft.AspNetCore.SignalR.Client
dotnet add src/Web package Serilog.AspNetCore

# Test packages
dotnet add tests/Domain.Tests package FluentAssertions
dotnet add tests/Domain.Tests package Moq
dotnet add tests/Domain.Tests package Bogus

dotnet add tests/Application.Tests package FluentAssertions
dotnet add tests/Application.Tests package Moq
dotnet add tests/Application.Tests package Bogus
```

## Phase 4: Directory.Build.props

Create `Directory.Build.props` in the solution root with this content:

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>false</TreatWarningsAsErrors>
  </PropertyGroup>
</Project>
```

Then remove `<TargetFramework>`, `<Nullable>`, and `<ImplicitUsings>` from each individual .csproj file since they are now centralized.

## Phase 5: Clean Up

```bash
rm -f src/Domain/Class1.cs
rm -f src/Contracts/Class1.cs
rm -f src/Application/Class1.cs
rm -f src/Infrastructure/Class1.cs
rm -f tests/Domain.Tests/UnitTest1.cs
rm -f tests/Application.Tests/UnitTest1.cs
```

## Phase 6: .editorconfig

Create `.editorconfig` in solution root:

```ini
root = true

[*]
indent_style = space
indent_size = 4
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true

[*.cs]
csharp_style_namespace_declarations = file_scoped:warning
csharp_style_var_for_built_in_types = false:suggestion
csharp_style_var_when_type_is_apparent = true:suggestion
dotnet_sort_system_directives_first = true
```

## Phase 7: .gitignore

```
bin/
obj/
.vs/
*.user
*.suo
*.DotSettings.user
appsettings.*.local.json
.env
```

## Phase 8: Verify

```bash
dotnet build
```

Build must succeed with zero errors. Fix anything that fails.

Verify Domain.csproj has NO `<PackageReference>` items:
```bash
cat src/Domain/BistAnalyzer.Domain.csproj
```

Verify Contracts.csproj has NO `<PackageReference>` items and NO `<ProjectReference>` items:
```bash
cat src/Contracts/BistAnalyzer.Contracts.csproj
```

If any `<PackageReference>` exists in Domain.csproj or Contracts.csproj, remove it.
If any `<ProjectReference>` exists in Contracts.csproj, remove it.

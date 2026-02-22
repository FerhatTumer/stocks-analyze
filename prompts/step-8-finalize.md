# Step 8: Final Verification & CI

Execute all phases sequentially.

## Phase 1: Architecture Verification

Verify the dependency rule is not violated. Check each .csproj:

```bash
echo "=== Domain.csproj (must have ZERO PackageReference and ZERO ProjectReference) ==="
cat src/Domain/BistAnalyzer.Domain.csproj

echo "=== Contracts.csproj (must have ZERO PackageReference and ZERO ProjectReference) ==="
cat src/Contracts/BistAnalyzer.Contracts.csproj

echo "=== Application.csproj (must reference ONLY Domain + Contracts) ==="
cat src/Application/BistAnalyzer.Application.csproj

echo "=== Infrastructure.csproj (must reference Application + Contracts, gets Domain transitively) ==="
cat src/Infrastructure/BistAnalyzer.Infrastructure.csproj

echo "=== Web.csproj (must reference ONLY Contracts — NO Domain/Application/Infrastructure) ==="
cat src/Web/BistAnalyzer.Web.csproj
```

Fix any violations found.

## Phase 2: EF Core Migration

Create the initial migration:

```bash
dotnet ef migrations add InitialCreate -p src/Infrastructure -s src/API -o Persistence/Migrations
```

Verify migration was created:
```bash
ls src/Infrastructure/Persistence/Migrations/
```

## Phase 3: Build & Test

```bash
dotnet build --configuration Release
dotnet test --configuration Release --no-build --verbosity normal
```

Both must pass. Fix anything that fails.

## Phase 4: GitHub Actions CI

Create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

env:
  DOTNET_VERSION: '9.0.x'

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: ${{ env.DOTNET_VERSION }}

      - name: Restore
        run: dotnet restore

      - name: Build
        run: dotnet build --configuration Release --no-restore

      - name: Test
        run: dotnet test --configuration Release --no-build --verbosity normal
```

## Phase 5: Final Build Check

```bash
dotnet build
dotnet test
```

Everything must pass.

## Phase 6: Verify Docker

```bash
docker compose config
```

Must be valid.

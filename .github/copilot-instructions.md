# BistAnalyzer — Clean Architecture (.NET 9)

## Solution Structure
```
BistAnalyzer.sln
src/
├── Domain/               # Entities, Value Objects, Enums, Domain Events
├── Contracts/            # Shared DTOs, Result types — referenced by Application, API, Web
├── Application/          # Interfaces (Ports), Use Cases, Scoring Service
├── Infrastructure/       # EF Core (PostgreSQL), Redis, External API Providers, Hangfire Jobs
├── API/                  # Minimal API Endpoints, SignalR Hub, Hangfire Dashboard
└── Web/                  # Blazor Server Dashboard
tests/
├── Domain.Tests/
└── Application.Tests/
```

## Dependency Rule — NEVER VIOLATE
```
Domain            → NOTHING (zero NuGet, zero project refs, only .NET BCL)
Contracts         → NOTHING (pure DTOs, Result types — zero project refs, zero NuGet)
Application       → Domain + Contracts only (+ no heavy framework packages)
Infrastructure    → Application + Domain + Contracts (+ EF Core, Redis, Hangfire, Skender.Stock.Indicators, Polly v8 / Microsoft.Extensions.Http.Resilience, HTTP clients, SignalR.Core)
API               → Application + Infrastructure + Contracts (Composition Root)
Web               → Contracts only (HTTP client ile iletişim, doğrudan domain/application/infra referansı YOK)
```

Before writing ANY code, identify which layer it belongs to. If you are about to add a `using` or reference that violates the dependency rule above, STOP and restructure.

## Domain Layer Rules
- ZERO external dependencies. No NuGet packages. No project references. Only .NET BCL.
- Entities have private setters. State changes through behavior methods.
- Constructors are `private`. Use static factory methods: `Entity.Create(...)`.
- Protected parameterless constructors for ORM hydration.
- Collections: private `List<T>` + public `IReadOnlyCollection<T>` exposure.
- Value Objects: C# `record` types (immutable by design).
- Domain Events: C# `record` types.
- Enums: standard C# enums.
- All date types: `DateTime` in UTC. Use `DateTime.UtcNow`.
- Throw `ArgumentException` or custom domain exceptions for business rule violations.
- Use `Guid` as Id type. EF Core does NOT auto-generate — assign `Guid.NewGuid()` in factory methods.
- No EF Core attributes or references.

## Contracts Layer Rules
- ZERO project references. ZERO NuGet packages.
- Contains all shared DTOs (AlarmDto, StockDto, StockAnalysisDto, etc.).
- Contains `Result<T>` / `Result` types for consistent error handling across layers.
- Contains TechnicalIndicators record.
- All types are C# records (immutable).
- Referenced by Application, Infrastructure, API, and Web.

## Application Layer Rules
- Contains interfaces (ports) that Infrastructure implements.
- Use Cases as simple command/query records + handler classes.
- NO MediatR — use manual `ICommandHandler<TCommand, TResult>` and `IQueryHandler<TQuery, TResult>`.
- `StockScoringService` contains ALL scoring business logic.
- No EF Core references. No direct database access.
- All async methods accept `CancellationToken`.
- DTOs are defined in Contracts layer (not here).
- Handlers return `Result<T>` for expected failures (e.g., not found, validation).
- Must have its own `DependencyInjection.cs` to register handlers and services.

## Infrastructure Layer Rules
- EF Core with PostgreSQL (Npgsql).
- Fluent API only — NO Data Annotations.
- Table names: snake_case (PostgreSQL convention).
- Separate `IEntityTypeConfiguration<T>` per entity.
- Enum to string conversion.
- Value Object → Owned Entity or JSON column (jsonb for complex types).
- Index naming: `ix_{table}_{column}`.
- No cascade delete.
- `AsNoTracking()` for all read queries.
- Concurrency tokens (`xmin` system column) on Alarm and WatchlistItem entities.
- All external HTTP calls: .NET 8+ resilience pipelines (Microsoft.Extensions.Http.Resilience) with retry + circuit breaker.
- Rate limiting per provider (BigPara: 2 req/s, Yahoo: 500ms between, KAP: 1 req/s) — use Polly RateLimiterStrategy.
- Redis for caching with explicit TTL per key pattern.
- Hangfire for background jobs with cron schedules.
- SignalR Hub defined here (requires Microsoft.AspNetCore.SignalR.Core package).
- HybridStockPriceProvider: `GetLatestPricesAsync` → BigPara, `GetHistoricalPricesAsync` → Yahoo Finance.

## API Layer Rules
- Minimal API (NOT controllers). All endpoints in extension methods per feature.
- Global exception handler middleware for unhandled errors (return ProblemDetails).
- Endpoints return `Results.Ok()`, `Results.NotFound()`, `Results.BadRequest()` based on `Result<T>`.
- Pagination support on list endpoints: `?page=1&pageSize=20` (default 20, max 100).
- SignalR Hub for real-time alarm push.
- Hangfire Dashboard at `/hangfire`.
- Health checks for PostgreSQL, Redis, external APIs.
- Serilog + Seq for structured logging.
- CancellationToken on all async endpoints.
- Consistent JSON responses.

## Web (Blazor) Layer Rules
- Blazor Server — communicates with API via HttpClient.
- Bootstrap 5 (CDN).
- ApexCharts.Blazor for charts.
- SignalR connection to AlarmHub for real-time updates.
- Türkçe arayüz (all labels and messages in Turkish).
- Responsive design.
- AlarmLevel colors: StrongBuy=green, Buy=blue, Watch=yellow.

## Naming Conventions
| Type | Pattern | Example |
|------|---------|---------|
| Entity | Descriptive noun | `Stock`, `StockPrice`, `Alarm` |
| Value Object | `record` type | `Ticker`, `AnalysisScore`, `AlarmDetails` |
| Domain Event | `{PastAction}` record | `BuySignalDetected`, `PriceAlertTriggered` |
| Interface (Port) | `I{Noun}Provider/Repository` | `IStockPriceProvider`, `IAlarmRepository`, `IMacroDataRepository`, `IKapAnnouncementRepository` |
| Provider (Infra) | `{Source}{Noun}Provider` | `BigParaStockPriceProvider`, `YahooFinanceProvider` |
| Repository | `{Entity}Repository` | `StockRepository`, `AlarmRepository` |
| Use Case Command | `{Verb}{Noun}Command` | `EvaluateStockCommand`, `AcknowledgeAlarmCommand` |
| Use Case Handler | `{Command}Handler` | `EvaluateStockHandler` |
| Background Job | `{Feature}Job` | `MarketDataSyncJob`, `AlarmEvaluationJob` |
| Blazor Page | `{Feature}.razor` | `StockDetail.razor`, `Alarms.razor` |
| Blazor Component | `{Feature}Card.razor` | `AlarmCard.razor`, `ScoreGauge.razor` |
| EF Config | `{Entity}Configuration` | `StockConfiguration`, `AlarmConfiguration` |
| Cache Key | `{domain}:{entity}:{scope}:{id}` | `stock:price:latest:THYAO` |
| DTO | `{Entity}Dto` | `AlarmDto`, `StockDto` (in Contracts) |
| Result Type | `Result<T>` / `Result` | `Result<StockAnalysisDto>` (in Contracts) |

## Code Style
- C# 13 / .NET 9. File-scoped namespaces.
- `sealed` on classes where appropriate.
- `record` for Value Objects, Domain Events, Commands, Queries, DTOs.
- Nullable reference types enabled everywhere.
- No `#region` blocks. One class per file.
- Use `const` for string literals and magic numbers.
- Turkish comments allowed. Turkish UI strings required.
- All configuration values from `appsettings.json` — no hardcoded URLs or keys.

## External API Reference

### BigPara (Anlık Fiyat)
- Hisse listesi: `GET /api/v1/hisse/list`
- Anlık detay: `GET /api/v1/borsa/hisseyuzeysel/{TICKER}`
- Headers: `Referer: https://bigpara.hurriyet.com.tr`, standard User-Agent
- No authentication required

### Yahoo Finance (Geçmiş + Finansallar)
- BIST ticker format: `{TICKER}.IS` (örn: `THYAO.IS`)
- Chart: `GET https://query1.finance.yahoo.com/v8/finance/chart/{TICKER}.IS?interval=1d&range=1y`
- Financials: `GET https://query2.finance.yahoo.com/v10/finance/quoteSummary/{TICKER}.IS?modules=financialData,defaultKeyStatistics,incomeStatementHistory,balanceSheetHistory,cashflowStatementHistory`
- Cookie session may be required — init with `GET https://finance.yahoo.com`

### TCMB EVDS (Makro Veri)
- Base: `https://evds2.tcmb.gov.tr/service/evds/`
- API Key required (from config)
- Series: `TP.FG.J0` (TÜFE), `TP.MB.AU.A` (faiz), `TP.DK.USD.A.YTL`, `TP.DK.EUR.A.YTL`

### KAP (Duyurular)
- RSS Feed: `https://www.kap.org.tr/tr/Bildirim/RSS`
- Parse with `System.ServiceModel.Syndication`

## Review Checklist — Apply to EVERY code generation
- [ ] Correct layer? Dependencies flow inward only?
- [ ] Domain: private constructor + factory method?
- [ ] Domain: no public setters, encapsulated collections?
- [ ] Domain: no NuGet packages?
- [ ] Contracts: no project references, no NuGet packages?
- [ ] Application: no Infrastructure references?
- [ ] Application: DTOs come from Contracts, not defined here?
- [ ] Infrastructure: Fluent API config, no Data Annotations?
- [ ] Infrastructure: Resilience pipelines (retry + circuit breaker) on all HTTP calls?
- [ ] Infrastructure: AsNoTracking on read queries?
- [ ] Infrastructure: Concurrency token on entities with concurrent writes?
- [ ] API: Thin endpoints, delegates to handlers?
- [ ] API: Global exception handler registered?
- [ ] API: List endpoints paginated?
- [ ] Web: references ONLY Contracts (no Domain/Application/Infrastructure)?
- [ ] All async methods have CancellationToken?
- [ ] DateTime.UtcNow used (not DateTime.Now)?
- [ ] Guid.NewGuid() in factory methods (not auto-generated)?
- [ ] Config values from appsettings, not hardcoded?
- [ ] Handlers return Result<T> for expected failures?

## What NEVER To Do
- ❌ Add NuGet packages to Domain or Contracts project
- ❌ Reference Infrastructure from Application
- ❌ Reference Domain/Application/Infrastructure from Web (only Contracts)
- ❌ Use public setters on domain entities
- ❌ Use `new Entity()` — always factory methods
- ❌ Use Data Annotations in Domain
- ❌ Cascade delete in EF configurations
- ❌ Put business logic in API endpoints or Infrastructure
- ❌ Use DateTime.Now instead of DateTime.UtcNow
- ❌ Hardcode API URLs or keys
- ❌ Skip resilience pipelines on external HTTP calls
- ❌ Use MediatR (manual handler pattern instead)
- ❌ Use Controllers (Minimal API instead)
- ❌ Reference API layer from Infrastructure (use abstractions for SignalR)
- ❌ Define DTOs in Application — use Contracts project
- ❌ Throw exceptions for expected failures — use Result<T> pattern
- ❌ Return unbounded lists from API — always paginate

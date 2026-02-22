# Step 4: API Layer (Minimal API + SignalR)

Generate the complete API Layer. No explanations. No comments outside code.
Follow the folder structure and rules exactly.

========================================
ARCHITECTURE RULES
========================================

- API layer must be inside: src/API
- Minimal API — NO controllers
- Depends on Application + Infrastructure + Contracts (Composition Root)
- Thin endpoints: only call handlers, no business logic
- Map Result<T> to HTTP responses: Success→200, NotFound→404, Failure→400
- Global exception handler middleware → returns ProblemDetails for unhandled exceptions
- Pagination on list endpoints: ?page=1&pageSize=20 (default 20, max 100)
- SignalR (included in ASP.NET Core shared framework — no extra NuGet needed)
- Hangfire Dashboard at /hangfire
- Health checks for PostgreSQL, Redis
- Serilog + Seq structured logging
- CancellationToken on all async endpoints
- Consistent JSON responses

========================================
ENDPOINTS
========================================

All endpoints grouped by feature in separate extension method classes.

**Stock Endpoints (API/Endpoints/StockEndpoints.cs):**
```
GET /api/stocks?page=1&pageSize=20       → GetAllActive stocks (paginated)
GET /api/stocks/{ticker}                 → Stock detail
GET /api/stocks/{ticker}/analysis        → Run analysis, return score
GET /api/stocks/{ticker}/prices?days=30  → Price history
GET /api/stocks/{ticker}/financials      → Latest financial statement
GET /api/stocks/{ticker}/announcements   → KAP announcements
```

**Alarm Endpoints (API/Endpoints/AlarmEndpoints.cs):**
```
GET  /api/alarms?onlyUnacknowledged=true&page=1&pageSize=20  → List alarms (paginated)
POST /api/alarms/{id}/acknowledge        → Acknowledge alarm
GET  /api/alarms/history?days=7&page=1&pageSize=20  → Alarm history (paginated)
```

**Watchlist Endpoints (API/Endpoints/WatchlistEndpoints.cs):**
```
GET    /api/watchlist                    → List watchlist
POST   /api/watchlist                    → Add to watchlist (body: ticker, priceAlertTarget?, minScoreThreshold)
DELETE /api/watchlist/{ticker}           → Remove from watchlist
```

**Macro Endpoints (API/Endpoints/MacroEndpoints.cs):**
```
GET /api/macro                           → Latest macro data
```

**Health Endpoint:**
```
GET /api/health                          → App health (DB + Redis)
```

========================================
SIGNALR HUB
========================================

**AlarmHub:**
- The AlarmHub class is defined in Infrastructure/Services/AlarmHub.cs
- API layer maps it at: /hubs/alarm via app.MapHub<AlarmHub>("/hubs/alarm")
- Client method: "ReceiveAlarm"
- Payload: AlarmDto
- No server-side methods needed (push only)
- Import: `using BistAnalyzer.Infrastructure.Services;`

========================================
PROGRAM.CS
========================================

Registration order:
1. Serilog configuration (bootstrap logger):
   ```csharp
   Log.Logger = new LoggerConfiguration()
       .MinimumLevel.Override("Microsoft", LogEventLevel.Information)
       .Enrich.FromLogContext()
       .WriteTo.Console()
       .WriteTo.Seq(builder.Configuration["Serilog:SeqUrl"] ?? "http://localhost:5341")
       .CreateLogger();
   builder.Host.UseSerilog();
   ```
2. Application DI (services.AddApplication())
3. Infrastructure DI (services.AddInfrastructure(config))
4. Redis distributed cache
5. Hangfire (AddHangfire + AddHangfireServer)
6. SignalR (builder.Services.AddSignalR())
7. Health checks (PostgreSQL + Redis)
8. CORS:
   ```csharp
   builder.Services.AddCors(options =>
   {
       options.AddPolicy("BlazorApp", policy =>
           policy.WithOrigins(
               "http://localhost:5001",  // local dev
               "http://web:8080"         // docker internal
           )
           .AllowAnyMethod()
           .AllowAnyHeader()
           .AllowCredentials());        // required for SignalR
   });
   ```

Middleware pipeline:
1. Global exception handler middleware (UseExceptionHandler → ProblemDetails)
2. Serilog request logging
3. CORS (app.UseCors("BlazorApp"))
4. Map endpoints (stocks, alarms, watchlist, macro)
5. Map AlarmHub (/hubs/alarm)
6. Map Hangfire Dashboard (/hangfire)
7. Map Health checks (/api/health)

Hangfire recurring job registration:
- MarketDataSyncJob: "*/15 * * * *"
- AlarmEvaluationJob: "*/15 * * * *"
- FinancialDataSyncJob: "0 23 * * 0"
- MacroDataSyncJob: "0 8 * * 1"
- KapAnnouncementSyncJob: "*/30 * * * *"

EF Core migration on startup (development only):
```csharp
if (app.Environment.IsDevelopment())
{
    using var scope = app.Services.CreateScope();
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    await db.Database.MigrateAsync();
}
```

========================================
APPSETTINGS
========================================

**appsettings.json:**
```json
{
  "ConnectionStrings": {
    "Default": "Host=localhost;Database=bist_analyzer;Username=bist;Password=bist123",
    "Redis": "localhost:6379"
  },
  "ExternalApis": {
    "BigParaBaseUrl": "https://bigpara.hurriyet.com.tr",
    "YahooFinanceBaseUrl": "https://query1.finance.yahoo.com",
    "YahooFinanceSummaryUrl": "https://query2.finance.yahoo.com",
    "TcmbEvdsBaseUrl": "https://evds2.tcmb.gov.tr/service/evds/",
    "TcmbEvdsApiKey": "",
    "KapRssFeedUrl": "https://www.kap.org.tr/tr/Bildirim/RSS"
  },
  "Cache": {
    "LatestPriceTtlMinutes": 15,
    "HistoricalPriceTtlHours": 6,
    "AnalysisScoreTtlMinutes": 15,
    "FinancialsTtlHours": 24,
    "MacroDataTtlHours": 6,
    "TickerListTtlHours": 24,
    "SectorPeTtlHours": 6
  },
  "Hangfire": {
    "DashboardEnabled": true
  },
  "Serilog": {
    "MinimumLevel": {
      "Default": "Information",
      "Override": {
        "Microsoft": "Warning",
        "Microsoft.EntityFrameworkCore": "Warning",
        "Hangfire": "Information"
      }
    },
    "SeqUrl": "http://localhost:5341"
  },
  "AllowedHosts": "*"
}
```

**appsettings.Development.json:**
```json
{
  "Serilog": {
    "MinimumLevel": {
      "Default": "Debug",
      "Override": {
        "Microsoft.EntityFrameworkCore.Database.Command": "Information"
      }
    }
  }
}
```

========================================
FOLDER STRUCTURE
========================================

src/API/
├── Endpoints/
│   ├── StockEndpoints.cs
│   ├── AlarmEndpoints.cs
│   ├── WatchlistEndpoints.cs
│   └── MacroEndpoints.cs
├── Middleware/
│   └── GlobalExceptionHandler.cs
├── Program.cs
├── appsettings.json
├── appsettings.Development.json
└── Dockerfile

========================================
DOCKERFILE
========================================

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY *.sln .
COPY Directory.Build.props .
COPY src/Domain/*.csproj src/Domain/
COPY src/Contracts/*.csproj src/Contracts/
COPY src/Application/*.csproj src/Application/
COPY src/Infrastructure/*.csproj src/Infrastructure/
COPY src/API/*.csproj src/API/
RUN dotnet restore src/API/BistAnalyzer.API.csproj
COPY src/ src/
RUN dotnet publish src/API -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .
EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080
ENTRYPOINT ["dotnet", "BistAnalyzer.API.dll"]
```

========================================
EXPECTED OUTPUT: ~10 files
========================================

Return full C# code for all files.
Each file separated with: // File: src/API/...
Only return code. No explanations.
Begin output now.

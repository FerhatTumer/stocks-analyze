# Step 3: Infrastructure Layer

Generate the complete Infrastructure Layer. No explanations. No comments outside code.
Follow the folder structure and rules exactly.

========================================
ARCHITECTURE RULES
========================================

- Infrastructure layer must be inside: src/Infrastructure
- Depends on Application, Domain, and Contracts layers
- Implements all Application layer interfaces
- EF Core configuration via Fluent API (NO data annotations)
- Table names: snake_case (stocks, stock_prices, alarms, etc.)
- PostgreSQL-specific features (jsonb for complex value objects)
- Concurrency tokens: use PostgreSQL `xmin` system column on Alarm and WatchlistItem
- Polly v8 (.NET 8+ resilience pipelines) retry + circuit breaker on ALL external HTTP calls
- Rate limiting: use Polly RateLimiterStrategy per provider (not just SemaphoreSlim)
- AsNoTracking() on all read queries
- Redis caching with explicit TTL
- Hangfire background jobs
- Microsoft.AspNetCore.SignalR.Core package for AlarmHub

========================================
PERSISTENCE — EF CORE
========================================

**AppDbContext (Infrastructure/Persistence/AppDbContext.cs):**
- DbSets: Stocks, StockPrices, FinancialStatements, MacroData, KapAnnouncements, Alarms, WatchlistItems
- OnModelCreating: apply all configurations from assembly

**Entity Configurations:**

StockConfiguration:
- Table: "stocks"
- PK: Id
- Ticker: Owned entity (value object), column "ticker", max length 10, required
- CompanyName: required, max 200
- Sector: required, max 100
- HasMany StockPrices → FK stock_id, OnDelete Restrict
- HasMany Alarms → FK stock_id, OnDelete Restrict
- Index: ix_stocks_ticker (unique), ix_stocks_sector

StockPriceConfiguration:
- Table: "stock_prices"
- PK: Id
- StockId: required, FK to stocks
- Interval: enum to string, max 20
- Index: ix_stock_prices_stock_id_timestamp (stock_id, timestamp DESC)
- Index: ix_stock_prices_stock_id_interval_timestamp (stock_id, interval, timestamp DESC)

FinancialStatementConfiguration:
- Table: "financial_statements"
- PK: Id
- StockId: required, FK
- Precision for decimals: (18, 2)
- Index: ix_financial_statements_stock_id_year_quarter

MacroDataConfiguration:
- Table: "macro_data"
- PK: Id
- Indicator: enum to string, max 50
- Index: ix_macro_data_indicator_date

KapAnnouncementConfiguration:
- Table: "kap_announcements"
- PK: Id
- StockId: required, FK
- Type: enum to string, max 50
- Index: ix_kap_announcements_stock_id_published_at (stock_id, published_at DESC)

AlarmConfiguration:
- Table: "alarms"
- PK: Id
- StockId: required, FK
- Type: enum to string, max 50
- Level: enum to string, max 20
- Details: JSON column (jsonb) — use OwnsOne with ToJson()
- Concurrency token: UseXminAsConcurrencyToken() — prevents double-acknowledge race conditions
- Index: ix_alarms_is_acknowledged_triggered_at (is_acknowledged, triggered_at DESC)

WatchlistItemConfiguration:
- Table: "watchlist_items"
- PK: Id
- StockId: required, FK
- Concurrency token: UseXminAsConcurrencyToken()
- Index: ix_watchlist_items_stock_id (unique)

**Repositories:**

StockRepository implements IStockRepository:
- All read queries use AsNoTracking()
- Include StockPrices where needed
- GetPricesAsync: filter by date range, order by timestamp DESC

AlarmRepository implements IAlarmRepository:
- GetUnacknowledgedAsync: filter IsAcknowledged == false, order by TriggeredAt DESC, AsNoTracking
- Support pagination: Skip/Take based on page/pageSize, return total count alongside items
- GetByIdAsync: tracking enabled (for Acknowledge updates)

WatchlistRepository implements IWatchlistRepository:
- GetAllActiveAsync: Include(x => x.Stock) for CompanyName in DTO mapping, AsNoTracking
- GetByStockIdAsync: Include(x => x.Stock), AsNoTracking

MacroDataRepository implements IMacroDataRepository:
- GetLatestAsync: get latest record per indicator, AsNoTracking
- GetByIndicatorAsync: filter by indicator and date range, AsNoTracking
- SaveAsync: upsert by indicator + date combination

KapAnnouncementRepository implements IKapAnnouncementRepository:
- GetByStockIdAsync: filter by stock_id and date range, order by published_at DESC, AsNoTracking
- GetRecentAsync: all announcements within N days, AsNoTracking
- SaveAsync: bulk insert (skip existing by KapUrl)
- ExistsByKapUrlAsync: check if announcement already exists

========================================
DATA PROVIDERS — EXTERNAL APIs
========================================

**BigParaStockPriceProvider (Infrastructure/DataProviders/BigParaStockPriceProvider.cs):**

Implements: IStockPriceProvider (GetLatestPricesAsync + GetAllBistTickersAsync)
GetHistoricalPricesAsync → throw NotSupportedException (BigPara has no history)

Endpoints:
- All tickers: GET {BaseUrl}/api/v1/hisse/list
- Single stock: GET {BaseUrl}/api/v1/borsa/hisseyuzeysel/{TICKER}

HTTP Config:
- BaseAddress from config: ExternalApis:BigParaBaseUrl
- Timeout: 10s
- Headers: Referer=https://bigpara.hurriyet.com.tr, User-Agent=Mozilla/5.0

JSON mapping:
- SONDEGER → Close, HACIM → Volume, ACILIS → Open, GUNLUKYUKSEK → High, GUNLUKDUSUK → Low
- Timestamp = DateTime.UtcNow (BigPara has no timestamp)

Polly: Use .NET 8+ resilience pipeline — AddStandardResilienceHandler() or custom pipeline with Retry (3x exponential 2s, 4s, 8s) + CircuitBreaker (5 failures, 60s break).
Rate limit: max 2 requests/second (use SemaphoreSlim or Polly RateLimiter)

**YahooFinanceProvider (Infrastructure/DataProviders/YahooFinanceProvider.cs):**

Implements: IStockPriceProvider (GetHistoricalPricesAsync) + IFinancialDataProvider
GetLatestPricesAsync → throw NotSupportedException (use BigPara for realtime)
GetAllBistTickersAsync → throw NotSupportedException (use BigPara for ticker list)

Ticker format: {TICKER}.IS (e.g., THYAO.IS)

Chart endpoint: GET https://query1.finance.yahoo.com/v8/finance/chart/{TICKER}.IS?interval=1d&range=1y
- Parse: chart.result[0].timestamp[], indicators.quote[0].{open,high,low,close,volume}[]
- Convert Unix timestamps to DateTime UTC

Financials endpoint: GET https://query2.finance.yahoo.com/v10/finance/quoteSummary/{TICKER}.IS?modules=financialData,defaultKeyStatistics,incomeStatementHistory,balanceSheetHistory,cashflowStatementHistory
- Map fields as specified in AGENTS.md section 6.2

HTTP Config:
- Timeout: 15s
- User-Agent + Accept headers
- Cookie session: GET https://finance.yahoo.com first to get cookies

Polly: Use .NET 8+ resilience pipeline — Retry (3x exponential 3s, 6s, 12s) + CircuitBreaker (3 failures, 120s break).
Rate limit: min 500ms between requests

404 or missing data → return null, log warning, do NOT throw

**HybridStockPriceProvider (Infrastructure/DataProviders/HybridStockPriceProvider.cs):**

Implements: IStockPriceProvider (Facade)
- GetLatestPricesAsync → delegates to BigParaStockPriceProvider
- GetHistoricalPricesAsync → delegates to YahooFinanceProvider
- GetAllBistTickersAsync → delegates to BigParaStockPriceProvider

**KapDataProvider (Infrastructure/DataProviders/KapDataProvider.cs):**

Implements: IKapDataProvider
- RSS Feed URL from config: ExternalApis:KapRssFeedUrl
- Parse with System.ServiceModel.Syndication (SyndicationFeed.Load)
- IsSignificant keywords: "temettü", "kar payı", "sermaye artırımı", "birleşme", "devralma", "özel durum", "finansal sonuçlar", "yönetim kurulu kararı"
- AnnouncementType mapping by keyword

Polly: Use .NET 8+ resilience pipeline — Retry 3x (5s fixed). Rate limit: 1 req/s

**TcmbEvdsProvider (Infrastructure/DataProviders/TcmbEvdsProvider.cs):**

Implements: IMacroDataProvider
- Base URL from config: https://evds2.tcmb.gov.tr/service/evds/
- API Key from config: ExternalApis:TcmbEvdsApiKey
- Series: TP.FG.J0 (CPI), TP.MB.AU.A (policy rate), TP.DK.USD.A.YTL, TP.DK.EUR.A.YTL

Polly: Use .NET 8+ resilience pipeline — Retry 3x + CircuitBreaker

========================================
TECHNICAL ANALYSIS
========================================

**TechnicalAnalysisService (Infrastructure/Services/TechnicalAnalysisService.cs):**

Implements: ITechnicalAnalysisService (from Application/Interfaces)
Uses Skender.Stock.Indicators library internally.
Converts StockPrice list to Quote list for Skender.

Methods:
- CalculateRsi(IEnumerable<StockPrice> prices, int period = 14) → decimal?
- CalculateSma(IEnumerable<StockPrice> prices, int period) → decimal?
- IsGoldenCross(IEnumerable<StockPrice> prices) → bool
- IsRecentGoldenCross(IEnumerable<StockPrice> prices, int days = 5) → bool
- CalculateVolumeRatio(IEnumerable<StockPrice> prices, int period = 20) → decimal?
- Get52WeekLow(IEnumerable<StockPrice> prices) → decimal?
- BuildTechnicalIndicators(IEnumerable<StockPrice> prices) → TechnicalIndicators

========================================
CACHE — REDIS
========================================

**CacheKeys (Infrastructure/Cache/CacheKeys.cs):**
```
stock:price:latest:{ticker}       TTL: 15 min
stock:price:history:{ticker}      TTL: 6 hours
stock:analysis:score:{ticker}     TTL: 15 min
stock:financials:{ticker}         TTL: 24 hours
macro:data:all                    TTL: 6 hours
bist:tickers:all                  TTL: 24 hours
```

**CachedStockPriceProvider (Infrastructure/Cache/CachedStockPriceProvider.cs):**
Decorator over IStockPriceProvider — checks Redis first, falls back to actual provider.

========================================
BACKGROUND JOBS — HANGFIRE
========================================

**MarketDataSyncJob (Infrastructure/Jobs/MarketDataSyncJob.cs):**
- Cron: */15 * * * * (every 15 min)
- Only runs during market hours: 09:30-18:30 Turkey time, Mon-Fri
- Fetches latest prices from BigPara for all active stocks
- Saves to DB + Redis cache

**AlarmEvaluationJob (Infrastructure/Jobs/AlarmEvaluationJob.cs):**
- Cron: */15 * * * * (every 15 min, after market data sync)
- Evaluates each watchlist stock via EvaluateStockCommand
- Creates alarms if score threshold reached
- Notifies via IAlarmNotifier (SignalR)
- IMPORTANT: Uses ONLY cached/persisted data from DB. Does NOT call external APIs directly.
  All external data should already be synced by MarketDataSyncJob, FinancialDataSyncJob, etc.

**FinancialDataSyncJob (Infrastructure/Jobs/FinancialDataSyncJob.cs):**
- Cron: 0 23 * * 0 (Sunday 23:00)
- Updates Yahoo Finance financials for all active stocks

**MacroDataSyncJob (Infrastructure/Jobs/MacroDataSyncJob.cs):**
- Cron: 0 8 * * 1 (Monday 08:00)
- Fetches TCMB EVDS macro data
- Saves to DB via IMacroDataRepository

**KapAnnouncementSyncJob (Infrastructure/Jobs/KapAnnouncementSyncJob.cs):**
- Cron: */30 * * * * (every 30 min)
- Fetches KAP RSS, saves new announcements via IKapAnnouncementRepository
- Skips already-saved announcements (check ExistsByKapUrlAsync)

========================================
SECTOR AVERAGE PROVIDER
========================================

**SectorAverageProvider (Infrastructure/Services/SectorAverageProvider.cs):**
Implements ISectorAverageProvider
- GetSectorPeRatioAsync: queries DB for all active stocks in same sector,
  joins latest FinancialStatement + latest StockPrice to compute P/E per stock,
  returns average. Uses AsNoTracking. Caches result in Redis (TTL: 6 hours, key: sector:pe:{sectorName}).
- If fewer than 3 stocks in sector, return null (not enough data for meaningful average).

========================================
SIGNALR NOTIFIER
========================================

**SignalRAlarmNotifier (Infrastructure/Services/SignalRAlarmNotifier.cs):**
Implements IAlarmNotifier
- Uses IHubContext<AlarmHub> to send "ReceiveAlarm" to all clients
- IMPORTANT: AlarmHub is defined in API layer. To avoid Infrastructure → API dependency,
  define a marker class in Infrastructure:
  ```csharp
  // Infrastructure/Services/AlarmHub.cs
  public sealed class AlarmHub : Hub { }
  ```
  The API layer re-exports this hub at /hubs/alarm via MapHub<AlarmHub>().
  This way IHubContext<AlarmHub> resolves correctly without crossing layer boundaries.

========================================
DEPENDENCY INJECTION
========================================

**DependencyInjection.cs (Infrastructure/DependencyInjection.cs):**
Extension method: AddInfrastructure(this IServiceCollection services, IConfiguration config)
Registers: DbContext, repositories, providers (including ISectorAverageProvider), cache, jobs, notifier, technical analysis

NOTE: Application layer also has its own DependencyInjection.cs (AddApplication) which registers
handlers and StockScoringService. API's Program.cs calls both: services.AddApplication() then services.AddInfrastructure(config).

========================================
FOLDER STRUCTURE
========================================

src/Infrastructure/
├── Persistence/
│   ├── AppDbContext.cs
│   ├── Configurations/
│   │   ├── StockConfiguration.cs
│   │   ├── StockPriceConfiguration.cs
│   │   ├── FinancialStatementConfiguration.cs
│   │   ├── MacroDataConfiguration.cs
│   │   ├── KapAnnouncementConfiguration.cs
│   │   ├── AlarmConfiguration.cs
│   │   └── WatchlistItemConfiguration.cs
│   └── Repositories/
│       ├── StockRepository.cs
│       ├── AlarmRepository.cs
│       ├── WatchlistRepository.cs
│       ├── MacroDataRepository.cs
│       └── KapAnnouncementRepository.cs
├── DataProviders/
│   ├── BigParaStockPriceProvider.cs
│   ├── YahooFinanceProvider.cs
│   ├── HybridStockPriceProvider.cs
│   ├── KapDataProvider.cs
│   └── TcmbEvdsProvider.cs
├── Services/
│   ├── TechnicalAnalysisService.cs
│   ├── SectorAverageProvider.cs
│   ├── SignalRAlarmNotifier.cs
│   └── AlarmHub.cs
├── Cache/
│   ├── CacheKeys.cs
│   └── CachedStockPriceProvider.cs
├── Jobs/
│   ├── MarketDataSyncJob.cs
│   ├── AlarmEvaluationJob.cs
│   ├── FinancialDataSyncJob.cs
│   ├── MacroDataSyncJob.cs
│   └── KapAnnouncementSyncJob.cs
└── DependencyInjection.cs

========================================
EXPECTED OUTPUT: ~29 files
========================================

Return full C# code for all files.
Each file separated with: // File: src/Infrastructure/...
Only return code. No explanations.
Begin output now.

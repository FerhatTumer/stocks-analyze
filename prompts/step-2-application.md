# Step 2: Application Layer

Generate the complete Application Layer. No explanations. No comments outside code.
Follow the folder structure and rules exactly.

========================================
ARCHITECTURE RULES
========================================

- Application layer must be inside: src/Application
- Depends on Domain + Contracts layers ONLY
- NO MediatR — use manual handler interfaces
- NO EF Core references
- All async methods accept CancellationToken
- DTOs and TechnicalIndicators are defined in Contracts project (NOT here)
- Handlers return Result<T> for expected failures (not exceptions)
- Interfaces define ports for Infrastructure to implement
- Must have DependencyInjection.cs to register handlers and services

========================================
INTERFACES (PORTS)
========================================

**ICommandHandler<TCommand, TResult>**
- Task<TResult> HandleAsync(TCommand command, CancellationToken ct)

**ICommandHandler<TCommand>** (void return)
- Task HandleAsync(TCommand command, CancellationToken ct)

**IQueryHandler<TQuery, TResult>**
- Task<TResult> HandleAsync(TQuery query, CancellationToken ct)

**IStockPriceProvider**
- GetLatestPricesAsync(string ticker, CancellationToken ct) → IEnumerable<StockPrice>
- GetHistoricalPricesAsync(string ticker, DateTime from, DateTime to, CancellationToken ct) → IEnumerable<StockPrice>
- GetAllBistTickersAsync(CancellationToken ct) → IEnumerable<string>

**IFinancialDataProvider**
- GetLatestFinancialsAsync(string ticker, CancellationToken ct) → FinancialStatement?

**IMacroDataProvider**
- GetLatestMacroDataAsync(CancellationToken ct) → IEnumerable<MacroData>

**IKapDataProvider**
- GetLatestAnnouncementsAsync(string ticker, CancellationToken ct) → IEnumerable<KapAnnouncement>

**IAlarmRepository**
- GetUnacknowledgedAsync(CancellationToken ct) → IEnumerable<Alarm>
- GetByIdAsync(Guid id, CancellationToken ct) → Alarm?
- AddAsync(Alarm alarm, CancellationToken ct)
- UpdateAsync(Alarm alarm, CancellationToken ct)

**IStockRepository**
- GetAllActiveAsync(CancellationToken ct) → IEnumerable<Stock>
- GetByTickerAsync(string ticker, CancellationToken ct) → Stock?
- AddAsync(Stock stock, CancellationToken ct)
- GetPricesAsync(Guid stockId, int days, CancellationToken ct) → IEnumerable<StockPrice>
- SavePricesAsync(IEnumerable<StockPrice> prices, CancellationToken ct)
- GetLatestFinancialAsync(Guid stockId, CancellationToken ct) → FinancialStatement?
- SaveFinancialAsync(FinancialStatement financial, CancellationToken ct)

**IWatchlistRepository**
- GetAllActiveAsync(CancellationToken ct) → IEnumerable<WatchlistItem>
- GetByStockIdAsync(Guid stockId, CancellationToken ct) → WatchlistItem?
- AddAsync(WatchlistItem item, CancellationToken ct)
- RemoveAsync(Guid id, CancellationToken ct)

**IMacroDataRepository**
- GetLatestAsync(CancellationToken ct) → IEnumerable<MacroData>
- GetByIndicatorAsync(MacroIndicator indicator, int days, CancellationToken ct) → IEnumerable<MacroData>
- SaveAsync(IEnumerable<MacroData> data, CancellationToken ct)

**IKapAnnouncementRepository**
- GetByStockIdAsync(Guid stockId, int days, CancellationToken ct) → IEnumerable<KapAnnouncement>
- GetRecentAsync(int days, CancellationToken ct) → IEnumerable<KapAnnouncement>
- SaveAsync(IEnumerable<KapAnnouncement> announcements, CancellationToken ct)
- ExistsByKapUrlAsync(string kapUrl, CancellationToken ct) → bool

**IAlarmNotifier**
- NotifyNewAlarmAsync(AlarmDto alarm, CancellationToken ct)

**ISectorAverageProvider**
- GetSectorPeRatioAsync(string sector, CancellationToken ct) → decimal?
  (Infrastructure calculates from persisted FinancialStatements + latest prices for stocks in same sector)

**ITechnicalAnalysisService**
- BuildTechnicalIndicators(IEnumerable<StockPrice> prices) → TechnicalIndicators

========================================
SCORING SERVICE
========================================

**StockScoringService** (in Application/Services/)

Constructor dependencies:
- ILogger<StockScoringService>

Method: CalculateScore(Stock stock, TechnicalIndicators indicators, FinancialStatement? financials, IEnumerable<MacroData> macroData, IEnumerable<KapAnnouncement> announcements) → AnalysisScore

Method: CalculateScore(Stock stock, TechnicalIndicators indicators, FinancialStatement? financials, IEnumerable<MacroData> macroData, IEnumerable<KapAnnouncement> announcements, decimal? sectorPeAverage) → AnalysisScore

NOTE: This is a pure calculation service. It receives pre-calculated TechnicalIndicators (computed in Infrastructure via Skender.Stock.Indicators). It does NOT call any provider or repository directly. It does NOT need to be async since it performs no I/O. The sectorPeAverage parameter is the average P/E ratio of other stocks in the same sector — fetched by the handler via ISectorAverageProvider before calling this method.

FUNDAMENTAL SCORE (max 40):
- F/K ratio below sectorPeAverage → +10, 20% below sectorPeAverage → additional +10 (skip if sectorPeAverage is null)
- F/DD < 1.0 → +8, < 1.5 → +5
- EBITDA growth YoY > 20% → +8, > 10% → +5
- Debt/Equity < 0.5 → +7, < 1.0 → +4
- Positive Free Cash Flow → +7

TECHNICAL SCORE (max 35):
- RSI 30-50 → +10 (oversold recovery)
- RSI < 30 → +5 (extreme oversold, risky)
- MA50 > MA200 (Golden Cross) → +10
- Golden Cross happened in last 5 days → +3 bonus
- Daily volume > 1.5x 20-day average → +8
- Price within 10% of 52-week low → +7

MACRO SCORE (max 15):
- Policy rate declining trend → +5
- CPI declining trend → +5
- USD/TRY deviation from 90-day avg < 5% → +5

SENTIMENT SCORE (max 10):
- Dividend announcement in last 30 days → +5
- Significant KAP announcement in last 30 days → +3
- Partnership announcement in last 30 days → +2

Use Skender.Stock.Indicators in Infrastructure for RSI/MA calculations.
StockScoringService receives pre-calculated indicator values, does NOT call Skender directly.
Define a TechnicalIndicators record to pass indicator data into the scoring service.

========================================
USE CASES
========================================

**EvaluateStock**
- Command: EvaluateStockCommand(string Ticker)
- Result: Result<EvaluateStockResult> where EvaluateStockResult(string Ticker, AnalysisScore Score, AlarmDetails Details, bool AlarmTriggered)
- Handler: EvaluateStockHandler
  Dependencies: IStockRepository, IMacroDataRepository, IKapAnnouncementRepository,
                ITechnicalAnalysisService, StockScoringService, IAlarmRepository,
                IAlarmNotifier, IWatchlistRepository, ISectorAverageProvider
  * Get stock from IStockRepository — return Result.NotFound if null
  * Get prices (250 days) from IStockRepository
  * Get financials from IStockRepository
  * Get macro data from IMacroDataRepository
  * Get KAP announcements from IKapAnnouncementRepository
  * Get sector P/E average via ISectorAverageProvider
  * Calculate TechnicalIndicators via ITechnicalAnalysisService (defined in Application/Interfaces)
  * Call StockScoringService.CalculateScore with TechnicalIndicators + sectorPeAverage
  * If score >= watchlist threshold → create Alarm, save via IAlarmRepository, notify via IAlarmNotifier
  * Return Result.Success(result)

**AcknowledgeAlarm**
- Command: AcknowledgeAlarmCommand(Guid AlarmId)
- Handler: AcknowledgeAlarmHandler → returns Result (void success or error)
  * Get alarm by id — return Result.NotFound if null
  * Call alarm.Acknowledge()
  * Save

**AddToWatchlist**
- Command: AddToWatchlistCommand(string Ticker, decimal? PriceAlertTarget, decimal MinScoreThreshold)
- Handler: AddToWatchlistHandler
  * Validate stock exists
  * Create WatchlistItem
  * Save

**RemoveFromWatchlist**
- Command: RemoveFromWatchlistCommand(string Ticker)
- Handler: RemoveFromWatchlistHandler

**GetAlarms**
- Query: GetAlarmsQuery(bool OnlyUnacknowledged = true, int Page = 1, int PageSize = 20)
- Result: GetAlarmsResult(IEnumerable<AlarmDto> Alarms, int TotalCount, int Page, int PageSize)
- Handler: GetAlarmsHandler

**GetStockAnalysis**
- Query: GetStockAnalysisQuery(string Ticker)
- Result: Result<StockAnalysisDto>
- Handler: GetStockAnalysisHandler
  Dependencies: IStockRepository, IMacroDataRepository, IKapAnnouncementRepository,
                ITechnicalAnalysisService, StockScoringService, IAlarmRepository,
                ISectorAverageProvider
  * Get stock from IStockRepository — return Result.NotFound if null
  * Get prices (250 days) from IStockRepository
  * Get latest financial from IStockRepository
  * Get macro data from IMacroDataRepository
  * Get announcements from IKapAnnouncementRepository (last 30 days)
  * Get sector P/E average via ISectorAverageProvider
  * Build TechnicalIndicators via ITechnicalAnalysisService
  * Calculate AnalysisScore via StockScoringService (pass sectorPeAverage)
  * Get recent alarms from IAlarmRepository
  * Map all data into StockAnalysisDto and return Result.Success

**GetWatchlist**
- Query: GetWatchlistQuery()
- Result: GetWatchlistResult(IEnumerable<WatchlistItemDto> Items)

**GetMacroData**
- Query: GetMacroDataQuery()
- Result: GetMacroDataResult(IEnumerable<MacroDataDto> Data)

========================================
DTOs (defined in src/Contracts/ — NOT here)
========================================

These DTOs are in the Contracts project. Application uses them via project reference.

- AlarmDto: Id, StockId, Ticker, Type, Level, CompositeScore, Message, Details, IsAcknowledged, TriggeredAt
- StockDto: Id, Ticker, CompanyName, Sector, IsActive
- StockAnalysisDto: Ticker, CompanyName, CurrentPrice, Score, Details, RecentAlarms, RecentAnnouncements
- StockPriceDto: Date, Open, High, Low, Close, Volume
- WatchlistItemDto: Id, Ticker, CompanyName, PriceAlertTarget, MinScoreThreshold, IsActive
- MacroDataDto: Indicator, Value, Date
- TechnicalIndicators: Rsi (decimal?), Ma50 (decimal?), Ma200 (decimal?), IsGoldenCross (bool), GoldenCrossRecent (bool), VolumeRatio (decimal?), PriceVs52WeekLow (decimal?)
- PaginatedResult<T>: Items (IEnumerable<T>), TotalCount (int), Page (int), PageSize (int)
- Result<T>: IsSuccess (bool), Value (T?), Error (string?), static Success(T), static Failure(string), static NotFound(string)
- Result: IsSuccess (bool), Error (string?), static Success(), static Failure(string), static NotFound(string)

========================================
FOLDER STRUCTURE
========================================

src/Contracts/
├── DTOs/
│   ├── AlarmDto.cs
│   ├── StockDto.cs
│   ├── StockAnalysisDto.cs
│   ├── StockPriceDto.cs
│   ├── WatchlistItemDto.cs
│   ├── MacroDataDto.cs
│   ├── TechnicalIndicators.cs
│   └── PaginatedResult.cs
└── Common/
    └── Result.cs

src/Application/
├── Interfaces/
│   ├── ICommandHandler.cs
│   ├── IQueryHandler.cs
│   ├── IStockPriceProvider.cs
│   ├── IFinancialDataProvider.cs
│   ├── IMacroDataProvider.cs
│   ├── IKapDataProvider.cs
│   ├── IAlarmRepository.cs
│   ├── IStockRepository.cs
│   ├── IWatchlistRepository.cs
│   ├── IMacroDataRepository.cs
│   ├── IKapAnnouncementRepository.cs
│   ├── ITechnicalAnalysisService.cs
│   ├── ISectorAverageProvider.cs
│   └── IAlarmNotifier.cs
├── Services/
│   └── StockScoringService.cs
├── UseCases/
│   ├── EvaluateStock/
│   │   ├── EvaluateStockCommand.cs
│   │   └── EvaluateStockHandler.cs
│   ├── AcknowledgeAlarm/
│   │   ├── AcknowledgeAlarmCommand.cs
│   │   └── AcknowledgeAlarmHandler.cs
│   ├── AddToWatchlist/
│   │   ├── AddToWatchlistCommand.cs
│   │   └── AddToWatchlistHandler.cs
│   ├── RemoveFromWatchlist/
│   │   ├── RemoveFromWatchlistCommand.cs
│   │   └── RemoveFromWatchlistHandler.cs
│   ├── GetAlarms/
│   │   ├── GetAlarmsQuery.cs
│   │   └── GetAlarmsHandler.cs
│   ├── GetStockAnalysis/
│   │   ├── GetStockAnalysisQuery.cs
│   │   └── GetStockAnalysisHandler.cs
│   ├── GetWatchlist/
│   │   ├── GetWatchlistQuery.cs
│   │   └── GetWatchlistHandler.cs
│   └── GetMacroData/
│       ├── GetMacroDataQuery.cs
│       └── GetMacroDataHandler.cs
└── DependencyInjection.cs

========================================
EXPECTED OUTPUT: ~42 files (10 Contracts + 32 Application)
========================================

Return full C# code for all files.
Each file separated with: // File: src/Contracts/... or // File: src/Application/...
Only return code. No explanations.
Begin output now.

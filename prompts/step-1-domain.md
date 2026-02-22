# Step 1: Domain Layer

Generate the complete Domain Layer. No explanations. No comments outside code.
Follow the folder structure and rules exactly.

========================================
BUSINESS DOMAIN
========================================

BIST hisse senetlerini analiz eden, skorlayan ve alım sinyali tespit eden sistem.

**Entity: Stock (Aggregate Root)**
- Properties: Id (Guid), Ticker (Ticker value object), CompanyName (string, required), Sector (string, required), IsActive (bool), CreatedAt (DateTime UTC)
- Has many StockPrice (child collection)
- Has many Alarm (child collection)
- Business Rules:
  * CompanyName cannot be empty
  * Sector cannot be empty
  * Ticker is a value object (validated on creation)
  * Cannot add price to inactive stock

**Entity: StockPrice**
- Properties: Id (Guid), StockId (Guid), Open (decimal), High (decimal), Low (decimal), Close (decimal), Volume (long), Timestamp (DateTime UTC), Interval (PriceInterval enum)
- Business Rules:
  * All price values must be positive
  * Volume must be non-negative
  * Close must be between Low and High (inclusive)

**Entity: FinancialStatement**
- Properties: Id (Guid), StockId (Guid), Year (int), Quarter (int, 1-4), Revenue (decimal), Ebitda (decimal), NetIncome (decimal), TotalAssets (decimal), TotalDebt (decimal), Equity (decimal), FreeCashFlow (decimal), EarningsPerShare (decimal), BookValuePerShare (decimal), PublishedAt (DateTime UTC)
- Business Rules:
  * Quarter must be 1-4
  * Year must be > 2000
  * TotalAssets must be positive

**Entity: MacroData**
- Properties: Id (Guid), Indicator (MacroIndicator enum), Value (decimal), Date (DateTime UTC), Source (string)

**Entity: KapAnnouncement**
- Properties: Id (Guid), StockId (Guid), Title (string, required), Summary (string), KapUrl (string, required), Type (AnnouncementType enum), PublishedAt (DateTime UTC), IsSignificant (bool)
- Business Rules:
  * Title cannot be empty
  * KapUrl cannot be empty

**Entity: Alarm**
- Properties: Id (Guid), StockId (Guid), Stock (navigation property, readonly), Type (AlarmType enum), Level (AlarmLevel enum), CompositeScore (decimal), Message (string, required), Details (AlarmDetails value object), IsAcknowledged (bool), TriggeredAt (DateTime UTC), AcknowledgedAt (DateTime? UTC)
- Business Rules:
  * Message cannot be empty
  * CompositeScore must be 0-100
  * Cannot acknowledge an already acknowledged alarm
  * AcknowledgedAt set when Acknowledge() is called

**Entity: WatchlistItem**
- Properties: Id (Guid), StockId (Guid), Stock (navigation property, readonly), PriceAlertTarget (decimal?), MinScoreThreshold (decimal, default 60), IsActive (bool), AddedAt (DateTime UTC)
- Business Rules:
  * PriceAlertTarget must be positive when set
  * MinScoreThreshold must be 0-100

========================================
VALUE OBJECTS (C# records)
========================================

**Ticker**
- Value (string): uppercase, trimmed, non-empty
- Validation in constructor

**AnalysisScore**
- FundamentalScore (decimal, max 40)
- TechnicalScore (decimal, max 35)
- MacroScore (decimal, max 15)
- SentimentScore (decimal, max 10)
- Computed: TotalScore (sum, max 100)
- Method: GetAlarmLevel() → AlarmLevel based on TotalScore thresholds:
  * TotalScore >= 75 → StrongBuy
  * TotalScore >= 60 → Buy
  * TotalScore >= 45 → Watch
  * TotalScore < 45  → None

**AlarmDetails**
- Rsi, Ma50, Ma200, IsGoldenCross, PriceToEarnings, PriceToBook, EvToEbitda, DebtToEquity, UsdTryRate, PolicyRate, KapAnnouncementTitle
- All nullable (not every alarm has all details)

========================================
ENUMS
========================================

- AlarmType: CompositeScoreThreshold, GoldenCross, OversoldRecovery, PriceTargetReached, KapSignificantAnnouncement, VolumeSpike
- AlarmLevel: None, Watch, Buy, StrongBuy
- MacroIndicator: Cpi, PolicyRate, UsdTry, EurTry, CurrentAccountDeficit
- AnnouncementType: FinancialStatement, DividendAnnouncement, Partnership, Other
- PriceInterval: Daily, Weekly

========================================
DOMAIN EVENTS (C# records)
========================================

- BuySignalDetected: StockId (Guid), Ticker (string), Score (AnalysisScore), OccurredAt (DateTime)
- PriceAlertTriggered: StockId (Guid), Ticker (string), CurrentPrice (decimal), TargetPrice (decimal), OccurredAt (DateTime)

========================================
ARCHITECTURE RULES
========================================

- Domain layer must be inside: src/Domain
- No external libraries (only System.* BCL)
- No EF Core attributes or references
- Pure domain model only
- All business rules enforced inside entities
- Private constructors + static Create() factory methods
- Protected parameterless constructors for ORM hydration
- Collections: private List<T> + public IReadOnlyCollection<T>
- Guid.NewGuid() assigned in factory methods
- All DateTime must be UTC
- Value Objects are C# records (immutable)
- Domain Events are C# records

========================================
FOLDER STRUCTURE
========================================

src/Domain/
├── Entities/
│   ├── Stock.cs
│   ├── StockPrice.cs
│   ├── FinancialStatement.cs
│   ├── MacroData.cs
│   ├── KapAnnouncement.cs
│   ├── Alarm.cs
│   └── WatchlistItem.cs
├── ValueObjects/
│   ├── Ticker.cs
│   ├── AnalysisScore.cs
│   └── AlarmDetails.cs
├── Enums/
│   ├── AlarmType.cs
│   ├── AlarmLevel.cs
│   ├── MacroIndicator.cs
│   ├── AnnouncementType.cs
│   └── PriceInterval.cs
└── Events/
    ├── BuySignalDetected.cs
    └── PriceAlertTriggered.cs

========================================
EXPECTED OUTPUT: 16 files
========================================

Return full C# code for all 16 files.
Each file separated with: // File: src/Domain/...
Only return code. No explanations.
Begin output now.

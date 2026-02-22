# Step 7: Unit Tests

Generate unit tests. No explanations. No comments outside code.
Follow the folder structure and rules exactly.

========================================
ARCHITECTURE RULES
========================================

- Test framework: xUnit + Moq + FluentAssertions + Bogus
- Test naming: MethodName_Scenario_ExpectedResult
- AAA pattern (Arrange-Act-Assert)
- One assertion concept per test
- Mock only direct dependencies
- No shared mutable state between tests
- Deterministic tests

========================================
DOMAIN TESTS
========================================

**StockTests.cs:**
- Create_WithValidData_ShouldCreateStock
- Create_WithEmptyCompanyName_ShouldThrow
- Create_WithEmptyTicker_ShouldThrow
- Create_ShouldSetIdAndCreatedAt

**StockPriceTests.cs:**
- Create_WithValidData_ShouldCreatePrice
- Create_WithNegativeClose_ShouldThrow
- Create_WithNegativeVolume_ShouldThrow

**AlarmTests.cs:**
- Create_WithValidData_ShouldCreateAlarm
- Create_WithScoreOutOfRange_ShouldThrow
- Acknowledge_ShouldSetIsAcknowledgedAndDate
- Acknowledge_AlreadyAcknowledged_ShouldThrow

**WatchlistItemTests.cs:**
- Create_WithValidData_ShouldCreateItem
- Create_WithNegativePriceTarget_ShouldThrow
- Create_WithScoreOutOfRange_ShouldThrow

**TickerTests.cs:**
- Constructor_WithValidTicker_ShouldUppercase
- Constructor_WithEmpty_ShouldThrow
- Constructor_WithWhitespace_ShouldTrim

**AnalysisScoreTests.cs:**
- TotalScore_ShouldSumAllComponents
- GetAlarmLevel_Above75_ShouldReturnStrongBuy
- GetAlarmLevel_Above60_ShouldReturnBuy
- GetAlarmLevel_Above45_ShouldReturnWatch
- GetAlarmLevel_Below45_ShouldReturnNone

========================================
APPLICATION TESTS
========================================

**StockScoringServiceTests.cs (minimum 22 tests):**

NOTE: StockScoringService.CalculateScore receives a TechnicalIndicators record (not raw prices)
AND a decimal? sectorPeAverage parameter.
Tests should construct TechnicalIndicators directly with desired values.
No mocking of ITechnicalAnalysisService is needed — that's tested separately.

Fundamental scoring:
- Should_Score_FundamentalMax40_WhenAllCriteriaMaxed
- Should_Score_PE_10_WhenBelowSectorAverage
- Should_Score_PE_20_When20PercentBelowSector
- Should_Score_PE_0_WhenSectorAverageIsNull (skip PE scoring when no sector data)
- Should_Score_PB_8_WhenBelow1
- Should_Score_PB_5_WhenBelow1_5
- Should_Score_Ebitda_8_WhenGrowthAbove20Percent
- Should_Score_DebtEquity_7_WhenBelow0_5
- Should_Score_FCF_7_WhenPositive

Technical scoring:
- Should_Score_RSI_10_WhenBetween30And50
- Should_Score_RSI_5_WhenBelow30
- Should_Score_GoldenCross_10_WhenMA50AboveMA200
- Should_Score_GoldenCross_3Bonus_WhenRecent
- Should_Score_Volume_8_WhenAbove1_5xAverage
- Should_Score_52WeekLow_7_WhenWithin10Percent

Macro scoring:
- Should_Score_PolicyRate_5_WhenDeclining
- Should_Score_CPI_5_WhenDeclining
- Should_Score_FxStability_5_WhenDeviationBelow5Percent

Sentiment scoring:
- Should_Score_Dividend_5_WhenRecentAnnouncement
- Should_Score_Significant_3_WhenIsSignificant
- Should_Score_Partnership_2_WhenRecentPartnership

Integration:
- Should_Return_StrongBuy_WhenCompositeAbove75
- Should_Return_None_WhenNoDataAvailable

**EvaluateStockHandlerTests.cs:**
- Handle_WithValidTicker_ShouldReturnSuccessResult
- Handle_WithUnknownTicker_ShouldReturnNotFound
- Handle_WhenScoreAboveThreshold_ShouldCreateAlarm
- Handle_WhenScoreBelowThreshold_ShouldNotCreateAlarm
- Handle_ShouldCallAllProviders
- Handle_ShouldCallSectorAverageProvider

**AcknowledgeAlarmHandlerTests.cs:**
- Handle_WithValidAlarmId_ShouldAcknowledge
- Handle_WithInvalidAlarmId_ShouldReturnNotFound
- Handle_WithAlreadyAcknowledgedAlarm_ShouldReturnFailure

**AddToWatchlistHandlerTests.cs:**
- Handle_WithValidTicker_ShouldAdd
- Handle_WithUnknownTicker_ShouldReturnNotFound

**RemoveFromWatchlistHandlerTests.cs:**
- Handle_WithValidTicker_ShouldRemove
- Handle_WithUnknownTicker_ShouldReturnNotFound

**GetStockAnalysisHandlerTests.cs:**
- Handle_WithValidTicker_ShouldReturnAnalysis
- Handle_WithUnknownTicker_ShouldReturnNotFound
- Handle_ShouldIncludeRecentAlarms

========================================
TEST HELPERS
========================================

**TestDataFactory.cs (tests shared):**
- CreateStock(ticker?, companyName?, sector?)
- CreateStockPrices(stockId, count, startDate?)
- CreateFinancialStatement(stockId?)
- CreateMacroData(indicator?)
- CreateAlarm(stockId?)
Use Bogus for realistic data generation.

========================================
FOLDER STRUCTURE
========================================

tests/
├── Domain.Tests/
│   ├── Entities/
│   │   ├── StockTests.cs
│   │   ├── StockPriceTests.cs
│   │   ├── AlarmTests.cs
│   │   └── WatchlistItemTests.cs
│   ├── ValueObjects/
│   │   ├── TickerTests.cs
│   │   └── AnalysisScoreTests.cs
│   └── TestDataFactory.cs
└── Application.Tests/
    ├── Services/
    │   └── StockScoringServiceTests.cs
    ├── UseCases/
    │   ├── EvaluateStockHandlerTests.cs
    │   ├── AcknowledgeAlarmHandlerTests.cs
    │   ├── AddToWatchlistHandlerTests.cs
    │   ├── RemoveFromWatchlistHandlerTests.cs
    │   └── GetStockAnalysisHandlerTests.cs
    └── TestDataFactory.cs

========================================
EXPECTED OUTPUT: ~14 files
========================================

Return full C# code for all test files.
Each file separated with: // File: tests/...
Only return code. No explanations.
Begin output now.

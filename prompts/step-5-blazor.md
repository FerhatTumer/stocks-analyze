# Step 5: Blazor Server Dashboard

Generate the complete Blazor Server project. No explanations. No comments outside code.
Follow the folder structure and rules exactly.

========================================
ARCHITECTURE RULES
========================================

- Blazor Server project inside: src/Web
- References ONLY Contracts project (for shared DTOs like AlarmDto, StockDto etc.)
- Does NOT reference Domain, Application, or Infrastructure
- Communicates with API via HttpClient
- Bootstrap 5 via CDN
- ApexCharts.Blazor for charts
- SignalR client connection to AlarmHub
- Türkçe arayüz (all labels, messages in Turkish)
- Responsive design (mobile-friendly)
- AlarmLevel colors: StrongBuy=green (#28a745), Buy=blue (#007bff), Watch=yellow (#ffc107)

========================================
API CLIENT SERVICE
========================================

**BistApiClient (Web/Services/BistApiClient.cs):**
- Injected HttpClient with base address from config (ApiBaseUrl)
- All DTO types (StockDto, AlarmDto, etc.) come from BistAnalyzer.Contracts namespace
- Methods wrapping all API endpoints:
  * GetStocksAsync() → List<StockDto>
  * GetStockAsync(ticker) → StockDto
  * GetStockAnalysisAsync(ticker) → StockAnalysisDto
  * GetStockPricesAsync(ticker, days) → List<StockPriceDto>
  * GetAlarmsAsync(onlyUnacknowledged) → List<AlarmDto>
  * AcknowledgeAlarmAsync(alarmId)
  * GetWatchlistAsync() → List<WatchlistItemDto>
  * AddToWatchlistAsync(ticker, priceTarget, minScore)
  * RemoveFromWatchlistAsync(ticker)
  * GetMacroDataAsync() → List<MacroDataDto>

========================================
PAGES
========================================

**Index.razor (Ana Dashboard):**
- Market genel bakış: toplam aktif hisse, aktif alarm sayısı, watchlist sayısı
- Son 5 alarm kartı (AlarmCard component)
- Top 5 skorlu hisseler
- Türkçe başlıklar: "BIST Analiz Paneli", "Son Alarmlar", "En Yüksek Skorlar"

**Alarms.razor (Alarm Listesi):**
- Tüm alarmlar tablosu (filtreleme: Tümü / Okunmamış)
- Her satırda: Hisse, Tür, Seviye (renkli badge), Skor, Mesaj, Tarih, Onayla butonu
- Onayla butonu → API call → refresh list
- SignalR: yeni alarm geldiğinde otomatik listeye ekle

**Watchlist.razor (Watchlist Yönetimi):**
- Watchlist tablosu: Hisse, Şirket, Hedef Fiyat, Min Skor, Aktif/Pasif
- Ekleme formu: Ticker input, Hedef Fiyat (opsiyonel), Min Skor
- Silme butonu her satırda
- Türkçe: "Takip Listesi", "Hisse Ekle", "Hedef Fiyat", "Minimum Skor Eşiği"

**StockDetail.razor (Hisse Detayı — /stocks/{ticker}):**
- Hisse bilgileri: İsim, Sektör, Güncel Fiyat
- Skor göstergesi (ScoreGauge component)
- Fiyat grafiği (PriceChart component — son 90 gün)
- Teknik detaylar: RSI, MA50, MA200, Golden Cross
- Temel analiz: F/K, F/DD, FD/FAVÖK
- Son KAP duyuruları listesi
- Son alarmlar

**Macro.razor (Makro Göstergeler):**
- Grid layout: her gösterge bir kart (MacroIndicatorCard)
- Göstergeler: TÜFE, Politika Faizi, USD/TRY, EUR/TRY
- Türkçe: "Makro Göstergeler", "Enflasyon (TÜFE)", "Politika Faizi"

========================================
COMPONENTS
========================================

**AlarmCard.razor:**
- Input: AlarmDto
- Renk kodlu kart (Level'a göre border/badge rengi)
- İçerik: Ticker, Skor, Mesaj, Tarih
- Onayla butonu (eğer okunmamışsa)

**ScoreGauge.razor:**
- Input: decimal Score (0-100)
- Yuvarlak/yarım daire gauge göstergesi
- Renk: 0-44 kırmızı, 45-59 sarı, 60-74 mavi, 75-100 yeşil
- CSS ile veya basit SVG ile implement et

**PriceChart.razor:**
- Input: List<StockPriceDto> prices
- ApexCharts line chart: Kapanış fiyatı (primary Y axis)
- Bar chart overlay: Hacim (secondary Y axis)
- Responsive, Türkçe tarih formatı

**AlarmNotificationBadge.razor:**
- Header'da gösterilecek
- Okunmamış alarm sayısı (kırmızı badge)
- SignalR ile real-time güncelleme
- Tıklayınca /alarms sayfasına git

**MacroIndicatorCard.razor:**
- Input: MacroDataDto
- Kart: Gösterge adı (Türkçe), değer, tarih
- Yeşil/kırmızı ok (trend göstergesi — opsiyonel)

========================================
LAYOUT
========================================

**MainLayout.razor:**
- Bootstrap 5 navbar: "BIST Analyzer" brand
- Nav links: Ana Sayfa, Alarmlar, Takip Listesi, Makro
- AlarmNotificationBadge sağ üstte
- Responsive hamburger menu (mobil)

**NavMenu.razor:**
- Sidebar veya top nav
- Aktif sayfa vurgusu

========================================
SIGNALR INTEGRATION
========================================

- HubConnectionBuilder → /hubs/alarm (API base URL)
- On("ReceiveAlarm") → AlarmDto deserialize → update alarm list + badge count
- Auto-reconnect: 3 attempts with exponential backoff
- Connection state göstergesi (bağlı/bağlantı kesik)

========================================
PROGRAM.CS (Web)
========================================

```csharp
// HttpClient for API communication
builder.Services.AddHttpClient<BistApiClient>(client =>
{
    client.BaseAddress = new Uri(builder.Configuration["ApiBaseUrl"]!);
});

// Blazor Server
builder.Services.AddRazorPages();
builder.Services.AddServerSideBlazor();
```

========================================
DOCKERFILE (Web)
========================================

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:9.0 AS build
WORKDIR /src
COPY *.sln .
COPY Directory.Build.props .
COPY src/Contracts/*.csproj src/Contracts/
COPY src/Web/*.csproj src/Web/
RUN dotnet restore src/Web/BistAnalyzer.Web.csproj
COPY src/Contracts/ src/Contracts/
COPY src/Web/ src/Web/
RUN dotnet publish src/Web -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:9.0 AS runtime
WORKDIR /app
COPY --from=build /app/publish .
EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080
ENTRYPOINT ["dotnet", "BistAnalyzer.Web.dll"]
```

========================================
FOLDER STRUCTURE
========================================

src/Web/
├── Pages/
│   ├── Index.razor
│   ├── Alarms.razor
│   ├── Watchlist.razor
│   ├── StockDetail.razor
│   └── Macro.razor
├── Components/
│   ├── AlarmCard.razor
│   ├── ScoreGauge.razor
│   ├── PriceChart.razor
│   ├── AlarmNotificationBadge.razor
│   └── MacroIndicatorCard.razor
├── Layout/
│   ├── MainLayout.razor
│   └── NavMenu.razor
├── Services/
│   └── BistApiClient.cs
├── wwwroot/
│   └── css/
│       └── app.css
├── Program.cs
├── _Imports.razor
├── App.razor
├── appsettings.json
└── Dockerfile

========================================
EXPECTED OUTPUT: ~20 files
========================================

Return full C# code for all files.
Each file separated with: // File: src/Web/...
Only return code. No explanations.
Begin output now.

# TrendiePilot

Binance Spot, Binance Futures ve BIST 100 için teknik analiz, sinyal takibi ve piyasa görünümü sunan web platformu.

**Canlı site:** [trendiepilot-web.onrender.com](https://trendiepilot-web.onrender.com)

**Backend:** [trendiepilot-api.onrender.com](https://trendiepilot-api.onrender.com/health/live)

Platform emir göndermez ve kullanıcı adına işlem açmaz. LONG/SHORT ve yükseliş/düşüş ifadeleri teknik analiz senaryolarıdır. Analiz gücü, koşulların sağlanmasına dayalı bir puandır; başarı olasılığı veya getiri garantisi değildir.

## İçindekiler

- [Piyasalar ve özellikler](#piyasalar-ve-özellikler)
- [Mimari ve veri akışı](#mimari-ve-veri-akışı)
- [Teknolojiler ve dizinler](#teknolojiler-ve-dizinler)
- [Yerel kurulum](#yerel-kurulum)
- [Analiz botları](#analiz-botları)
- [API](#api)
- [Veri modeli ve saklama](#veri-modeli-ve-saklama)
- [Testler](#testler)
- [Yayınlama](#yayınlama)
- [Sorun giderme](#sorun-giderme)
- [Geliştirme ve güvenlik](#geliştirme-ve-güvenlik)

## Piyasalar ve özellikler

| Piyasa | Veri kaynağı | Analiz görünümü |
| --- | --- | --- |
| Binance Spot | Binance Spot fiyatları ve mumları | 15m, 1h, 4h, 1d; aktif sinyaller, geçmiş ve öne çıkan sinyaller |
| Binance Futures | Binance USDT teminatlı sürekli vadeli sözleşmeler | Spot ile aynı zaman dilimleri; ayrı fiyatlar, sinyaller ve sonuç takibi |
| BIST 100 | KAP endeks bileşenleri ve Yahoo Finance hisse verileri | Kapanmış 1 saatlik mumlara dayalı tek hisse analiz listesi |

### Binance tabloları

- Piyasa, zaman dilimi, sembol, yön ve minimum analiz gücü ile filtreleme.
- Giriş, güncel fiyat, fiyat değişimi, hedef, stop loss, açılış zamanı ve sonuç bilgisi.
- Koşulları sağlayan en güçlü sinyallerin öne çıkarılması.
- Sinyali oluşturan göstergelerin kategori renkleriyle gösterilmesi.
- Spot ve Futures kayıtlarının piyasa kimliğiyle ayrılması; aynı sembolün iki piyasadaki fiyatları birbirinin yerine kullanılmaz.

### BIST 100

- Son tamamlanan taramanın tüm hisseleri ve koşulları sağlayan sinyalleri.
- **Bugünün sinyalleri:** İstanbul tarihine göre biriken sinyaller; aynı hisse ve yön gün içinde tekrar eklenmez.
- **Favorilerim:** Yıldızla seçilen hisseler tarayıcının `localStorage` alanında saklanır. Kullanıcı hesabı veya cihazlar arası eşitleme yoktur; tarayıcı verileri silinirse favoriler de silinir.
- Satıra dokunarak EMA, RSI, MACD, ADX, ATR ve hacim gibi analiz değerlerinin incelenmesi.
- BIST 100, XAU/USD ve USD/TRY piyasa kartları.

BIST görünümü, kriptodaki aktif/geçmiş TP/SL sonuç takibinden farklıdır. Analiz fiyatı kaydedilmiş referans fiyattır; anlık işlem fiyatı değildir. Veri kaynağı gecikmeleri ve seans takvimi analizlerin güncelliğini etkileyebilir.

### Arayüz

Türkçe/İngilizce dil seçimi, koyu tema, mobil ve tablet düzenleri, kullanım rehberi ve iletişim sayfası bulunur. Arka plandaki sekmelerin gereksiz sorguları azaltılır; istekler ve önbellekler veri türüne göre yönetilir.

## Mimari ve veri akışı

```mermaid
flowchart LR
    Binance[Binance Spot / Futures] --> Crypto[Spot ve Futures Lambda botları]
    KAP[KAP bileşen listesi] --> BIST[BIST Lambda botu]
    Yahoo[Yahoo Finance] --> BIST
    EventBridge[EventBridge zamanlamaları] --> Crypto
    EventBridge --> BIST
    Crypto --> Mongo[(MongoDB Atlas)]
    BIST --> Mongo
    Mongo --> API[ASP.NET Core API - Render]
    Providers[Piyasa metrik sağlayıcıları] --> API
    API --> Web[Angular - Render Static Site]
    Binance -->|Tarayıcıdan güncel fiyat| Web
    Providers -->|Desteklenen metriklerde yedek veri yolu| Web
```

Üç bot ayrı Lambda fonksiyonları olarak çalışır. Backend, kaydedilmiş analizleri okur ve HTTP üzerinden sunar. Frontend statik dosyalardan oluşur; botları çalıştırmaz.

**Sinyal verisi ile güncel fiyat farklı kanallardan gelir.** Sinyaller backend/MongoDB üzerinden, tablodaki Binance güncel fiyatları ise tarayıcıdan doğrudan Binance public API üzerinden alınır. Bu nedenle backend sağlıklı olsa bile Binance bağlantısında sorun olduğunda güncel fiyatlar gösterilemeyebilir.

Piyasa görünümü Alternative.me, CoinGecko ve Binance verilerini kullanır. BTC + ETH RSI kartı iki varlığın kapanmış günlük mumlarından hesaplanır; tüm kripto piyasasının ortalama RSI değeri değildir. Altcoin/BTC kartı ise uygun 50 altcoinin BTC karşısındaki 30 günlük performansını karşılaştırır.

## Teknolojiler ve dizinler

| Bileşen | Teknoloji |
| --- | --- |
| Web | Angular 22, TypeScript 6, RxJS, Bootstrap 5 |
| API | ASP.NET Core / .NET 10, MongoDB.Driver |
| Botlar | Python 3.11, pandas, NumPy, TA-Lib, requests, PyMongo |
| Veri | MongoDB Atlas; atomik yazımlar için transaction desteği |
| Web yayını | Render Static Site + Render Docker Web Service |
| Bot yayını | AWS Lambda container image, ECR, EventBridge, CloudWatch |

```text
trendiepilot-web/
├── backend-service/
│   ├── backend-service/       # API, modeller, servisler ve Dockerfile
│   ├── MetricTests/           # Metrik sağlayıcıları ve önbellek kontrolleri
│   ├── SignalTests/           # İzole MongoDB ile API/sinyal kontrolleri
│   ├── BistPreviewTests/      # BIST görünümü ve okuma kontrolleri
│   └── EndToEndHost/          # Uçtan uca test sunucusu
├── bot-service/
│   ├── main.py               # Spot/Futures CLI ve Lambda giriş noktası
│   ├── runner.py             # Çalışma bütçesi ve tarama koordinasyonu
│   ├── v1_pipeline.py        # Sürüm kontrollü sinyal akışı
│   ├── outcome_evaluator.py  # Kronolojik sonuç değerlendirmesi
│   ├── contract_repository.py
│   ├── bist_lambda.py        # Ayrı BIST Lambda giriş noktası
│   ├── bist_*.py             # BIST veri, analiz, saklama ve araştırma modülleri
│   ├── deployment/           # Bot dağıtım tanımları
│   ├── scripts/              # Bakım ve doğrulama araçları
│   └── tests/                # Birim ve izole entegrasyon testleri
├── frontend-service/frontend/
│   ├── src/app/              # Sayfalar, bileşenler, servisler ve çeviriler
│   ├── public/               # Logolar ve statik kaynaklar
│   └── scripts/              # Hosting yapılandırma üretimi ve testleri
├── contracts/               # Veri sözleşmeleri
├── deployment/web/          # Web üretim ayarları ve paketleme kontrolleri
├── tests/                   # Depo düzeyindeki test araçları
└── global.json              # .NET SDK sürümü
```

`bist_*` dosyalarının bir kısmı araştırma/karşılaştırma araçlarıdır. Depoda bulunmaları bu yöntemlerin canlı botta kullanıldığı anlamına gelmez. Canlı BIST yolu `bist_lambda.py` üzerinden başlar; mevcut hisse analizi trend devamı yaklaşımını kullanır.

## Yerel kurulum

Komutlar aksi belirtilmedikçe depo kökünde, **PowerShell** üzerinde çalıştırılır.

### Gereksinimler

- Git.
- `global.json` ile uyumlu .NET SDK: **10.0.404** veya izin verilen daha yeni yama sürümü.
- Node.js **24.23.0 veya üzeri 24.x**, npm **11.x**.
- Bot geliştirme için Python **3.11** ve TA-Lib native kütüphanesi **0.4.0**.
- Yerel/test MongoDB erişimi; bot transaction testleri için replica set.
- Container çalışmaları için Docker.

```powershell
git clone https://github.com/enesbuyukbas/trendiepilot-web.git
cd trendiepilot-web
```

### Backend

Bağlantı bilgilerini kaynak dosyaya yazmak yerine ortam değişkenleriyle verin. Aşağıdaki örnek yerel MongoDB içindir:

```powershell
$env:MongoDB__ConnectionString = 'mongodb://127.0.0.1:27017'
$env:MongoDB__DatabaseName = 'cryptoDB'
$env:MongoDB__EnableContractReads = 'true'
$env:MongoDB__EnableBistAnalysisReads = 'true'
$env:Cors__AllowedOrigins__0 = 'http://localhost:4200'
$env:Hosting__HttpsRedirect = 'false'

dotnet restore backend-service/backend-service/backend-service.csproj --locked-mode
dotnet run --project backend-service/backend-service/backend-service.csproj --launch-profile http
```

- API: `http://localhost:5008`
- Swagger: `http://localhost:5008/swagger` (yalnız Development ortamında)
- Süreç kontrolü: `http://localhost:5008/health/live`
- MongoDB dahil sağlık kontrolü: `http://localhost:5008/health`

`__`, .NET ortam değişkenlerinde iç içe ayarların ayırıcısıdır: `MongoDB__ConnectionString`, `MongoDB:ConnectionString` ayarına karşılık gelir.

Boş veritabanıyla başlatıldığında sinyal üretilmez. Backend yalnız okuma katmanıdır; test verisi veya botun oluşturduğu kayıtlar gerekir. Geliştirme ve test veritabanlarını canlı ortamdan ayrı tutun.

### Frontend

Ayrı bir terminalde:

```powershell
cd frontend-service/frontend
npm ci
npm start
```

Arayüz `http://localhost:4200` adresinde açılır. Geliştirme proxy'si `/api` isteklerini `http://localhost:5008` adresine iletir. Yerel frontend'i açmak için Lambda botlarını yerelde başlatmak gerekmez.

### Python ortamı

```powershell
cd bot-service
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

TA-Lib Python paketi native TA-Lib kütüphanesine ihtiyaç duyar. Kurulum sorunlarında bağımlılık sürümlerini rastgele yükseltmek yerine depodaki Dockerfile'ı kullanın; Dockerfile native kütüphaneyi derler ve sabitlenmiş hesaplama ortamını kurar.

## Analiz botları

### Spot ve Futures

Kapanmış mumlar kullanılır. Kripto analizinde mevcut geçmişin en fazla 2.000 mumu değerlendirilir:

| Zaman dilimi | Asgari geçmiş | Sinyal geçerliliği | Sonuçlanan kayıt saklama* |
| --- | ---: | ---: | ---: |
| 15m | 1.000 mum | 4 saat | 3 gün |
| 1h | 1.000 mum | 24 saat | 7 gün |
| 4h | 750 mum | 4 gün | 15 gün |
| 1d | 750 mum | 14 gün | 30 gün |

\* Doğrulanmış `expired` kayıtlar bu saklama pencerelerinden farklı olarak doğrudan temizliğe uygun hale gelir.

EMA 20/50/200, RSI 14, ATR 14, ADX 14, MACD 12/26/9, ROC 10 ve hacim koşulları değerlendirilir. Hedef/stop seviyeleri ATR ve zaman dilimine ait risk/ödül parametrelerinden üretilir. Kurallar için `analysis_parameters.py`, geçmiş politikası için `indicator_policy.py`, geçerlilik ve saklama için `signal_contract.py` esas alınır.

Yerel botu yalnız hazırlanmış geliştirme replica set'i ve v1 şemasıyla çalıştırın:

```powershell
# bot-service dizininde; adres yerel geliştirme veritabanına aittir.
$env:MONGODB_URI = 'mongodb://127.0.0.1:27017/?replicaSet=dev-rs'
$env:SIGNAL_PIPELINE_MODE = 'v1'
$env:SIGNAL_IMPLEMENTATION_REVISION = (git rev-parse HEAD)

python main.py --market spot --timeframe 15m --show-top 0
python main.py --market usdt_perpetual --timeframe 15m --show-top 0
```

Bu komutlar **veritabanına yazar** ve tek çalışmadan sonra sonlanır. Kripto repository'si `cryptoDB` veritabanını kullanır. Bot, onaylanmış v1 saklama indekslerini kontrol eder; eksik indeksleri otomatik oluşturan bir kurulum komutu değildir. `SIGNAL_PIPELINE_MODE` varsayılan olarak kapalıdır. Public piyasa verisi için Binance işlem hesabı veya emir yetkili API anahtarı gerekmez.

Lambda giriş noktası `main.handler` olur. Event örnekleri:

```json
{"market":"spot","timeframe":"15m"}
```

```json
{"market":"usdt_perpetual","timeframe":"1h"}
```

Sonuç takibi, girişten itibaren fiyat kanıtını kronolojik değerlendirir. İstek ve süre bütçesi bittiğinde ilerleme kaydedilir; sonraki çalışmada devam edilir. Yeni sinyal taramaları için ayrı çalışma payı bırakılır. Mum kapanışı beklemek, gerçek veri boşluğu ve bütçe nedeniyle ertelenmek aynı durum olarak değerlendirilmez.

### BIST

BIST ayrı `bist_lambda.handler` giriş noktasını ve şu ayarları kullanır:

| Değişken | Amaç |
| --- | --- |
| `BIST_ENABLED` | `true` olduğunda çalışmayı etkinleştirir |
| `BIST_MONGODB_URI` | BIST'e ait bağlantı bilgisi; kripto URI'sine geri dönmez |
| `BIST_MONGODB_DATABASE` | Hedef veritabanı |
| `BIST_IMPLEMENTATION_REVISION` | Analizi üreten kaynak commit'inin tam SHA değeri |

Endeks üyeleri KAP'tan alınır; BIST 100 sabit bir sembol listesi kabul edilmez. Yahoo 1h verileri, gerekli yerlerde 15m kanıtlarıyla kontrol edilir. Eksik fiyatlar uydurulmaz. Koşulları sağlayamayan veya verisi doğrulanamayan hisseler için neden bilgisi korunur.

Depodaki BIST zamanlama tanımı hafta içi İstanbul saatiyle **11:45–17:45**, saat başına bir çalışmadır (`cron(45 8-14 ? * MON-FRI *)`, UTC). Handler ayrıca uygun seans aralığını kontrol eder. Takvim tanımının kapsamı 2026 ile sınırlıdır; sonraki yılın tatil/yarım gün takvimi gözden geçirilmelidir. Dağıtım tanımı, AWS'deki ayarın anlık doğrulaması değildir.

## API

| Yol | İşlev |
| --- | --- |
| `GET /health/live` | API süreci ayakta mı? |
| `GET /health` | MongoDB dahil sağlık kontrolü |
| `GET /api/v1/signals/filtered` | Sayfalanmış Spot/Futures sinyalleri |
| `GET /api/v1/signals/top` | Filtrelere uygun öne çıkan sinyaller |
| `GET /api/v1/signals` | Sinyal listesi |
| `GET /api/v1/bist/analysis` | Son tamamlanan BIST analizi |
| `GET /api/v1/bist/today` | İstanbul tarihine göre bugünün BIST sinyalleri |
| `GET /api/metrics/fng` | Bitcoin korku/açgözlülük |
| `GET /api/metrics/market-cap` | Toplam kripto piyasa değeri |
| `GET /api/metrics/altseason` | 30 günlük altcoin/BTC karşılaştırması |
| `GET /api/metrics/avg-rsi` | BTC ve ETH günlük RSI ortalaması |
| `GET /api/metrics/bist` | BIST 100, ons altın ve USD/TRY kartları |

Örnek:

```text
/api/v1/signals/filtered?market=usdt_perpetual&timeframe=1h&status=open&page=1&pageSize=25
```

| Parametre | Değerler / varsayılan |
| --- | --- |
| `market` | `spot` (varsayılan), `usdt_perpetual` |
| `timeframe` | `15m` (varsayılan), `1h`, `4h`, `1d` |
| `status` | `open`, `closed`; isteğe bağlı |
| `symbol` | Sembol araması; en fazla 64 karakter |
| `direction` | `BUY`, `SELL` |
| `minStrength` | 0–100 |
| `page` | En az 1; varsayılan 1 |
| `pageSize` | 1–1.000; varsayılan 25 |

Geçersiz filtreler `400` döndürür. v1 okuması kapalıysa ilgili API `503` döndürür. Eski `/api/v1/signals/legacy` geçmişi kaldırılmıştır ve `410 Gone` yanıtı verir. Yeni entegrasyonlarda v1 yollarını kullanın.

## Veri modeli ve saklama

| Koleksiyon | İçerik |
| --- | --- |
| `signal_v1` | Spot/Futures sinyal sözleşmeleri, giriş, son gözlem, sonuç ve doğrulama ilerlemesi |
| `signal_observations_v1` | Tekrarlanan gözlem/yazımları engelleyen küçük kayıtlar |
| `signal_scopes_v1` | Piyasa, sembol, zaman dilimi ve strateji kapsamı |
| `signal_strategies_v1` | Sürümlü strateji tanımları |
| `bot_runs` | Piyasa/zaman dilimi için son çalışma özetleri |
| `bot_scan_state` | Son tarama ve başarı durumu |
| `bist_equity_current_v1` | Son tam BIST taraması ve tarama kilidi |
| `bist_equity_today_v1` | Gün içinde tekilleştirilmiş BIST sinyalleri |

- Kripto sinyalinin ilk giriş bilgisi sabittir; yeni gözlemler ayrı alanda tutulur.
- Spot/Futures ayrımı `contract.market` ile yapılır. BIST kayıtları ayrı koleksiyonlardadır.
- Geçerlilik süresinin bitmesi ile sonucun doğrulanması farklıdır. Doğrulaması bekleyen sinyal sırf zamanı geçti diye silinmez.
- Doğrulanmış `expired` kayıtlar TTL temizliğine hemen uygun hale gelir. Tekrar yazımı engelleyen küçük kayıtlar için bir günlük ek koruma vardır.
- Diğer terminal sonuçlar zaman dilimine göre 3/7/15/30 günlük saklama politikasını kullanır.
- BIST gün içi kayıtları bir sonraki İstanbul gece yarısında sona erer. Son tam tarama ise her taramada yenilenir; her saat ayrı, sınırsız bir geçmiş biriktirilmez.
- TTL temizliği asenkrondur; belgenin süresi dolar dolmaz fiziksel olarak silinmesi garanti değildir.

Eski `signals` ve migration backup koleksiyonları güncel çalışma akışının veri kaynağı değildir. Eski bakım/migration araçlarını yeni kurulumun rutin adımı olarak çalıştırmayın.

## Testler

### Frontend

```powershell
cd frontend-service/frontend
npm ci
npm test -- --watch=false --browsers=ChromeHeadless
npm run test:hosting
npm run build
```

Headless testler Chrome/Chromium gerektirir. Hosting paketi ayrıca aşağıdaki yayınlama bölümündeki `API_BASE_URL` ile doğrulanır.

### Backend

Depo kökünde:

```powershell
dotnet run --project backend-service/MetricTests/MetricTests.csproj
dotnet run --project backend-service/BistPreviewTests/BistPreviewTests.csproj
```

Bu projeler çalıştırılabilir test harness'leridir; yalnız `dotnet test` çağırmak bütün kontrolleri çalıştırmaz. `SignalTests` ayrı yerel veritabanı, run ID ve sahiplik işareti ister; üretim URI'si kabul etmez. Kurulum sözleşmesi `backend-service/SignalTests/Program.cs` dosyasındadır.

### Bot

Python ortamı etkin ve bağımlılıklar kurulu olmalıdır:

```powershell
cd bot-service
python -m unittest discover -s tests -p 'test_*.py'
```

MongoDB entegrasyon testleri ayrıca hazırlanmış yerel replica set gerektirir:

```powershell
# Yalnız izole test veritabanı hazırlığı tamamlandıktan sonra:
python -m unittest discover -s tests/integration -p 'test_*.py'
```

`CRYPTOBOT_TEST_MONGODB_URI`, `127.0.0.1` üzerindeki `cryptobot-a03` replica set'ini ve `cryptobot_test_a03_<12-haneli-hex>` veritabanını göstermelidir. Test sahiplik kaydı da zorunludur; tam doğrulama kuralları `bot-service/tests/mongo_test_support.py` içindedir. Bu testler veri yazar/siler; canlı MongoDB üzerinde çalıştırılmaz.

## Yayınlama

### Mevcut yerleşim

Web arayüzü ve API Render'dadır. Eski Cloudflare Pages projesi kaldırılmıştır. AWS'deki üç analiz botu bu web dağıtımından bağımsızdır.

`deployment/web/hosting-settings.json` önceki Koyeb/Cloudflare hazırlığından kalmış bir şablondur; mevcut yayın adresleri ve sağlayıcıları için bu bölüm esas alınmalıdır.

### Render backend

| Ayar | Değer |
| --- | --- |
| Servis türü | Docker Web Service |
| Branch | `main` |
| Build context | Depo kökü (`.`) |
| Dockerfile | `backend-service/backend-service/Dockerfile` |
| Port | `8080` |
| Health check | `/health/live` |

Gerekli ortam değişkenleri:

```text
MongoDB__ConnectionString=<hosting ortamında gizli değer>
Cors__AllowedOrigins__0=https://trendiepilot-web.onrender.com
```

Dockerfile, `deployment/web/backend.production.json` dosyasını üretim ayarı olarak kullanır. Bu dosya v1 ve BIST okumalarını etkinleştirir; bağlantı sırrı içermez. TLS hosting katmanında sonlanır. Sağlık kontrolünde süreç ve veritabanı erişimi ayrı uçlardan izlenebilir.

### Render frontend

| Ayar | Değer |
| --- | --- |
| Servis türü | Static Site |
| Branch | `main` |
| Root directory | `frontend-service/frontend` |
| Build command | `npm ci && npm run build:hosting` |
| Publish directory | `dist/frontend/browser` |
| `NODE_VERSION` | `24.23.0` |
| `API_BASE_URL` | `https://trendiepilot-api.onrender.com` |
| SPA rewrite | `/*` → `/index.html` (Rewrite) |

Hosting build örneği:

```powershell
cd frontend-service/frontend
$env:API_BASE_URL = 'https://trendiepilot-api.onrender.com'
npm run build:hosting
```

Build, `hosting-config.js` içine yalnız public API adresini yazar. Bu adres HTTPS origin olmalıdır; path, query veya kimlik bilgisi içeremez. Frontend'e eklenen her ayar tarayıcıdan görülebilir: bağlantı parolası veya API sırrı burada saklanmaz.

`hosting-config.js` için `Cache-Control: no-store`, `index.html` için `Cache-Control: no-cache` kullanın. Dosya adında hash bulunan JS/CSS varlıkları farklı önbellek politikasıyla sunulabilir.

Static Site dosyaları CDN üzerinden servis edilir; backend süreciyle aynı işlem/bellek alanını kullanmaz. Ancak kullanıcıların API istekleri backend'e yük getirir. Ücretsiz servislerde uyku, trafik ve build kotaları olabilir; güncel limitler için [Render ücretsiz servis belgelerine](https://render.com/docs/free) bakın. Ücretsiz kullanım, sınırsız kapasite veya kesintisiz yanıt garantisi değildir.

### AWS botları

Bot image'ı `bot-service/Dockerfile` ile üretilir. Spot/Futures `main.handler`, BIST `bist_lambda.handler` kullanır. Image güncellemesi, hedef Lambda ve EventBridge girdileri piyasa bazında ayrı yönetilir.

Web arayüzünü/API'yi yayınlamak için botları yeniden dağıtmak gerekmez. Bot değişikliklerinde yalnız hedef piyasayı güncelleyin; CloudWatch çalışma özeti, tamamlanan taramalar ve sonuç takibi ilerlemesini ayrıca doğrulayın.

## Sorun giderme

| Belirti | Kontrol |
| --- | --- |
| API kök adresi boş/404 | Kök sayfa bir arayüz değildir; `/health/live` veya Development ortamında `/swagger` kullanın. |
| `/health/live` başarılı, `/health` başarısız | MongoDB bağlantı bilgisi, erişim izni ve ağ erişimini kontrol edin. |
| Sinyaller var, güncel fiyatlar yok | Tarayıcının Binance ticker isteğini inceleyin. Backend sağlıklı olsa da dış fiyat bağlantısı kesilebilir. |
| `ERR_CONNECTION_RESET` | Bağlantı HTTP yanıtı alınmadan kesilmiş olabilir. Tek başına Binance'in çöktüğünü veya kota aşıldığını kanıtlamaz. |
| CORS hatası | Frontend'in tam origin adresini backend `Cors__AllowedOrigins__N` ayarlarıyla karşılaştırın. |
| Yenilenen `/guide` veya `/contact` sayfası 404 | Static Site SPA rewrite kuralını kontrol edin. |
| İlk API isteği yavaş | Ücretsiz backend'in uykudan uyanması ile gerçek servis hatasını ayırın. |
| Metrik kartı boş | Sağlayıcı bağlantısı, HTTP durum kodu, bekleme süresi ve geçerli önbelleği kontrol edin; olmayan veriyi üretmeyin. |
| BIST analizi güncellenmiyor | Son tamamlanan taramayı, seans/tatil takvimini, Yahoo mum zamanlarını ve BIST çalışma logunu kontrol edin. |
| Sinyal geçerliliği bitti ama kayıt duruyor | Sonuç doğrulaması henüz tamamlanmamış olabilir; bekleyen kayıtları topluca silmeyin. |
| TTL sonrası alan hemen küçülmüyor | Belge sayısı ve ayrılmış disk alanı farklı ölçülerdir; yalnız storage size değerinden silmenin başarısız olduğu sonucu çıkmaz. |

## Geliştirme ve güvenlik

- Değişiklikleri kapsamı belli `feature/...`, `fix/...` veya `docs/...` branch'lerinde hazırlayın.
- İlgili testleri çalıştırın; davranış değişikliklerinde piyasa ayrımını ve mevcut kayıtlarla uyumu doğrulayın.
- `.env`, yerel `appsettings` dosyaları, parolalar, erişim anahtarları ve gerçek veri yedeklerini Git'e eklemeyin.
- API okuma erişimini, bot yazma erişimini ve BIST yetkilerini ihtiyaçlarına göre sınırlandırın.
- Üretim verisiyle test çalıştırmayın; bakım/silme araçlarının hedefini ve koşullarını kontrol edin.
- Şema, strateji veya hesaplama değişikliklerini sürümleyin; geçmiş sinyal girişlerini yeniden hesaplayarak değiştirmeyin.

Depo genelinde bir açık kaynak lisans dosyası bulunmamaktadır; kullanım ve yeniden dağıtım koşulları için proje sahibiyle iletişime geçin. Coin ve hisse logolarının kaynak/lisans bilgileri ilgili `public/coin-logos` ve `public/bist-logos` dizinlerindedir.

Bu platform bilgilendirme amaçlıdır; yatırım tavsiyesi sunmaz ve gerçekleşmiş işlem/getiri raporu değildir.

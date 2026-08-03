`# Giải thích toàn bộ hệ thống (bản cập nhật đầy đủ)

> Tài liệu này viết cho người **chưa biết gì**, giải thích từ khái niệm cơ bản
> tới từng dòng code quan trọng. Đây là bản **cập nhật** thay thế tài liệu cũ
> (`GIAI-THICH-PROJECT.md`) — vì hệ thống đã thay đổi lớn: từ "1 nhà hàng" lên
> **nhiều nhà hàng cùng lúc (multi-tenant)**, thêm **nhiều lớp bảo mật**, và
> thêm **hệ thống Cyber** song song với CUKCUK.

---

## MỤC LỤC

0. [Bạn đang có những gì trong tay](#0-bạn-đang-có-những-gì-trong-tay)
1. [Nên đọc code theo thứ tự nào](#1-nên-đọc-code-theo-thứ-tự-nào)
2. [Ôn nhanh 3 khái niệm nền tảng](#2-ôn-nhanh-3-khái-niệm-nền-tảng)
3. [Kiến trúc tổng thể: Multi-tenant + Đa luồng](#3-kiến-trúc-tổng-thể-multi-tenant--đa-luồng)
4. [Đi qua từng file của CukcukWebhookApi](#4-đi-qua-từng-file-của-cukcukwebhookapi)
5. [Luồng dữ liệu đầy đủ - ví dụ 2 nhà hàng cùng lúc](#5-luồng-dữ-liệu-đầy-đủ---ví-dụ-2-nhà-hàng-cùng-lúc)
6. [Bảo mật: API Key + Mã hoá SecretKey](#6-bảo-mật-api-key--mã-hoá-secretkey)
7. [Hiệu năng và khả năng chịu tải](#7-hiệu-năng-và-khả-năng-chịu-tải)
8. [Phần mở rộng: Tích hợp Cyber](#8-phần-mở-rộng-tích-hợp-cyber)
9. [Tổng kết khái niệm quan trọng](#9-tổng-kết-khái-niệm-quan-trọng)

---

## 0. Bạn đang có những gì trong tay

Qua quá trình làm việc, đã có **5 project/gói code** ra đời. Hiểu rõ vai trò
từng cái sẽ giúp bạn không bị rối:

| #   | Tên                        | Vai trò                                                                                               | Còn dùng không?                                           |
| --- | -------------------------- | ----------------------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| 1   | `CukcukApiClient`          | Console app đầu tiên, gọi thử tất cả API CUKCUK (paging Employees/Orders/...)                         | Tool học/thử nghiệm, không chạy nền                       |
| 2   | `CukcukSyncService`        | Windows Service, tự chạy vào giờ cố định mỗi ngày, đồng bộ toàn bộ dữ liệu (mô hình "tự hỏi định kỳ") | Vẫn dùng được nếu muốn sync định kỳ song song với webhook |
| 3   | `CukcukSignatureTester`    | Tool debug, thử nhiều công thức build chữ ký `SignatureInfo` để tìm ra công thức đúng                 | Chỉ dùng khi cần debug lại chữ ký                         |
| 4   | **`CukcukWebhookApi`**     | **Web API chính** - nhận webhook, multi-tenant (nhiều nhà hàng), xử lý đa luồng, có bảo mật           | ✅ **Trọng tâm - đang phát triển chính**                  |
| 5   | **`CyberIntegrationFull`** | Tích hợp thêm hệ thống Cyber (đăng nhập + nhận webhook), dùng mô hình bảo mật webhook chuẩn ngành     | ✅ Đang xây dựng, sẽ ghép chung với #4                    |

Tài liệu này tập trung giải thích sâu **#4 và #5** vì đây là phần phức tạp
nhất và đang là trọng tâm. Nếu cần ôn lại #1-#3, xem tài liệu cũ hoặc hỏi lại.

---

## 1. Nên đọc code theo thứ tự nào

Nếu mở project lên mà không biết bắt đầu từ đâu, đi theo đúng thứ tự này —
mỗi bước xây trên hiểu biết của bước trước:

```
1. Program.cs                          <- "Bản vẽ lắp ráp" - biết có những
                                            gì, khớp nối với nhau ra sao
2. Data/Entities/*.cs                  <- Hình dạng dữ liệu (các "bảng")
3. Data/AppDbContext.cs                <- Cách các bảng liên kết với nhau
4. Webhooks/WebhookEventEnvelope.cs    <- Hiểu 1 "sự kiện" trông như thế nào
5. Controllers/WebhooksController.cs   <- Nơi tiếp nhận webhook (cửa vào)
6. Services/WebhookProcessingWorker.cs <- "Trái tim" xử lý ngầm, đa luồng
7. Cukcuk/CukcukApiService.cs          <- Cách gọi lại API CUKCUK thật
8. Services/EntityRefreshService.cs    <- Quyết định gọi API nào, lưu gì
9. Security/*.cs                       <- Các lớp bảo vệ (đọc sau cùng)
```

**Lý do đọc theo thứ tự này**: bạn cần biết "có những mảnh ghép nào" (bước 1)
trước khi hiểu "từng mảnh ghép chứa gì" (bước 2-3), rồi mới hiểu "chuyện gì
xảy ra khi có 1 sự kiện tới" (bước 4-8). Bảo mật (bước 9) nên đọc sau cùng vì
nó "bọc thêm" quanh luồng chính, không phải bản thân luồng chính.

---

## 2. Ôn nhanh 3 khái niệm nền tảng

Nếu bạn đã đọc tài liệu cũ, phần này có thể lướt qua. Nếu chưa, đọc kỹ vì mọi
thứ phía sau dựa trên 3 khái niệm này.

### 2.1. Webhook = "được báo tin", không phải "tự đi hỏi"

Ví dụ đời thường: thay vì bạn liên tục gọi điện hỏi nhà hàng "có đơn mới
chưa?" (tốn công, có độ trễ), bạn để lại **1 địa chỉ - 1 URL** để nhà hàng
**chủ động gọi báo bạn** ngay khi có chuyện xảy ra. Địa chỉ đó chính là 1
Controller trong code (`WebhooksController`, `CyberWebhooksController`).

### 2.2. BackgroundService = "người làm việc ngầm, không ngủ"

1 đoạn code kế thừa `BackgroundService` của .NET sẽ được khởi động **1 lần**
khi ứng dụng chạy, và **sống suốt vòng đời ứng dụng**, độc lập hoàn toàn với
từng request HTTP riêng lẻ. Nó là "người" đứng xử lý phía sau hậu trường,
trong khi Controller chỉ đứng ở "cửa vào" nhận đơn rồi trả lời ngay.

### 2.3. DI (Dependency Injection) = "cái hộp chứa sẵn mọi thứ cần dùng"

Thay vì mỗi nơi trong code tự `new SomeClass()`, mọi "linh kiện" (services)
được đăng ký sẵn 1 lần trong `Program.cs`, ai cần thì khai báo trong
constructor, .NET tự "rót" đúng đối tượng vào cho bạn dùng. Có 3 kiểu vòng
đời quan trọng:

| Kiểu        | Ý nghĩa                          | Dùng khi nào                                                    |
| ----------- | -------------------------------- | --------------------------------------------------------------- |
| `Singleton` | Tạo 1 lần, dùng chung mãi mãi    | Cần giữ trạng thái xuyên suốt (VD: cache token)                 |
| `Scoped`    | Tạo mới cho mỗi "phiên làm việc" | Làm việc với Database (mỗi lần xử lý 1 việc, 1 DbContext riêng) |
| `Transient` | Tạo mới mỗi lần gọi              | Hiếm dùng trong project này                                     |

---

## 3. Kiến trúc tổng thể: Multi-tenant + Đa luồng

### 3.1. "Multi-tenant" nghĩa là gì?

**Tenant** = 1 "khách thuê" — trong hệ thống này, mỗi **nhà hàng** là 1
tenant. "Multi-tenant" nghĩa là **1 hệ thống duy nhất, 1 database duy nhất,
phục vụ NHIỀU nhà hàng cùng lúc**, mỗi nhà hàng có cấu hình riêng (Domain,
AppID, SecretKey) và dữ liệu riêng, nhưng dùng chung code, chung server.

Ví dụ dễ hình dung: giống 1 chung cư (multi-tenant) có nhiều căn hộ (mỗi nhà
hàng), mỗi căn hộ có khoá riêng (cấu hình riêng), đồ đạc riêng (dữ liệu
riêng), nhưng dùng chung móng nhà, chung hệ thống điện nước (chung code,
chung server).

### 3.2. Vì sao cấu hình chuyển từ file vào Database?

Trước đây (1 nhà hàng), `appsettings.json` có sẵn 1 bộ `Domain/AppID/
SecretKey` cố định — đủ dùng. Giờ có **N nhà hàng**, không thể "hard-code" N
bộ giá trị vào file cấu hình (mỗi khi thêm nhà hàng mới phải sửa file, build
lại, deploy lại — rất bất tiện). Giải pháp: lưu vào **1 bảng trong Database**
(`RestaurantConfigs`), thêm nhà hàng mới = thêm 1 dòng dữ liệu qua API, không
cần đụng vào code hay deploy lại.

### 3.3. Sơ đồ tổng thể

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Nhà hàng A  │     │  Nhà hàng B  │     │  Nhà hàng C  │
│   (CUKCUK)   │     │   (CUKCUK)   │     │   (CUKCUK)   │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │ webhook            │ webhook            │ webhook
       │ (kèm Domain=A)     │ (kèm Domain=B)      │ (kèm Domain=C)
       └─────────────────────┼─────────────────────┘
                              ▼
                   ┌─────────────────────┐
                   │  WebhooksController  │  <- 1 điểm nhận DUY NHẤT cho
                   │  (1 endpoint chung)  │     TẤT CẢ nhà hàng
                   └──────────┬───────────┘
                              │ (đọc Domain, ghi log, enqueue, trả 202 ngay)
                              ▼
                   ┌─────────────────────┐
                   │  Hàng đợi CHUNG      │
                   └──────────┬───────────┘
                              │
                   ┌─────────────────────┐
                   │  Dispatcher (1 luồng)│  <- Đọc Domain, định tuyến
                   └──┬────────┬────────┬─┘
                      ▼        ▼        ▼
                 Hàng đợi  Hàng đợi  Hàng đợi
                 riêng A   riêng B   riêng C
                      │        │        │
                 Luồng xử lý  Luồng xử lý  Luồng xử lý
                    A            B            C
                 (song song, độc lập với nhau)
                      │        │        │
                      ▼        ▼        ▼
              ┌──────────────────────────────┐
              │   RestaurantConfigProvider    │  <- Tra đúng cấu hình
              │   (đọc từ DB, có cache)       │     (AppID/SecretKey) theo
              └──────────────┬────────────────┘     Domain tương ứng
                              ▼
              ┌──────────────────────────────┐
              │      CukcukApiService         │  <- Gọi CUKCUK thật, có
              │  (token riêng theo Domain)    │     token riêng từng nhà hàng
              └──────────────┬────────────────┘
                              ▼
              ┌──────────────────────────────┐
              │   SQL Server (có cột Domain    │
              │   trên mọi bảng dữ liệu)       │
              └──────────────────────────────┘
```

**Điểm mấu chốt cần nhớ**: có **1 hàng đợi chung** ban đầu (ai cũng gửi vào
đây), nhưng ngay sau đó được **"chia lô" (partition) theo Domain** — mỗi nhà
hàng có "làn đường" xử lý riêng, chạy song song với các nhà hàng khác,
nhưng bên trong 1 làn đường thì xử lý lần lượt (tránh 2 sự kiện của cùng 1
đơn hàng xử lý chồng chéo nhau).

---

## 4. Đi qua từng file của CukcukWebhookApi

### 4.1. `Data/Entities/RestaurantConfigEntity.cs` - "Sổ địa chỉ" của các nhà hàng

```csharp
public class RestaurantConfigEntity
{
    public int Id { get; set; }
    public string Domain { get; set; } = string.Empty;     // Khoá tra cứu
    public string AppID { get; set; } = string.Empty;
    public string SecretKey { get; set; } = string.Empty;  // Đã MÃ HOÁ khi lưu
    public string CompanyCode { get; set; } = string.Empty;
    public bool IsActive { get; set; } = true;
    ...
}
```

Đây là "cuốn sổ" lưu thông tin của **từng nhà hàng** — thay thế hoàn toàn cho
việc cấu hình cứng trong `appsettings.json` trước đây. `Domain` đóng vai trò
như "tên riêng" để tra cứu — khi có webhook đến kèm `Domain=nhahang01`, hệ
thống lật đúng trang sổ ghi `nhahang01` để lấy `AppID`/`SecretKey` tương ứng.

### 4.2. `Cukcuk/RestaurantConfigProvider.cs` - "Người tra sổ", nhưng nhớ tạm để đỡ mất công

```csharp
public async Task<RestaurantConfigEntity?> GetByDomainAsync(string domain, CancellationToken ct = default)
{
    if (_cache.TryGetValue(CacheKey(domain), out RestaurantConfigEntity? cached))
        return cached;   // Đã tra trước đó gần đây -> dùng lại, KHÔNG hỏi DB lại

    await using var db = await _dbContextFactory.CreateDbContextAsync(ct);
    var config = await db.RestaurantConfigs
        .AsNoTracking()
        .FirstOrDefaultAsync(x => x.Domain == domain && x.IsActive, ct);

    // Giải mã SecretKey ngay sau khi đọc (xem mục 6 - Bảo mật)
    ...

    _cache.Set(CacheKey(domain), config, TimeSpan.FromMinutes(5));
    return config;
}
```

**Tại sao cần cache?** Nếu mỗi lần xử lý 1 sự kiện webhook đều phải hỏi
Database "cấu hình nhà hàng này là gì" — với hàng nghìn sự kiện/ngày, đó là
hàng nghìn lần truy vấn DB **thừa thãi**, vì cấu hình 1 nhà hàng gần như
không bao giờ đổi trong ngày. Cache 5 phút giúp: hỏi DB 1 lần, dùng lại trong
5 phút tiếp theo cho MỌI sự kiện của nhà hàng đó.

**`IDbContextFactory` là gì, khác `AppDbContext` thông thường ở đâu?** Class
này được đăng ký `Singleton` (sống mãi), nhưng `DbContext` (kết nối DB)
**không được thiết kế để dùng chung giữa nhiều luồng cùng lúc** — nếu 2 nhà
hàng cùng lúc tra cứu, dùng chung 1 `DbContext` sẽ gây lỗi/dữ liệu sai. Giải
pháp: dùng `IDbContextFactory` để **tự tạo 1 `DbContext` ngắn hạn, dùng xong
vứt đi** cho mỗi lần tra cứu — an toàn khi nhiều luồng gọi đồng thời.

### 4.3. `Cukcuk/CukcukApiService.cs` - Phiên bản "biết phục vụ nhiều khách"

So với bản 1-nhà-hàng trước đây, thay đổi cốt lõi là **mọi hàm giờ nhận thêm
tham số `domain`**, và token được lưu **riêng cho từng nhà hàng**:

```csharp
private readonly ConcurrentDictionary<string, CachedTokenInfo> _tokensByDomain = new();
private readonly ConcurrentDictionary<string, SemaphoreSlim> _loginLocksByDomain = new();
```

Hãy tưởng tượng: thay vì 1 cái tủ đựng đúng 1 chìa khoá (bản cũ - 1 nhà
hàng, 1 token), giờ là **1 tủ có nhiều ngăn, mỗi ngăn đề tên 1 nhà hàng**,
mỗi ngăn đựng đúng chìa khoá (token) của riêng nhà hàng đó.
`ConcurrentDictionary` là loại "tủ" đặc biệt — an toàn khi nhiều luồng cùng
mở các ngăn khác nhau cùng lúc (không cần "xếp hàng" chờ nhau nếu đang mở
ngăn khác nhau).

```csharp
private async Task<CachedTokenInfo> EnsureTokenAsync(string domain, CancellationToken ct)
{
    if (_tokensByDomain.TryGetValue(domain, out var cached) && DateTime.UtcNow < cached.ExpiredAtUtc)
        return cached;   // Ngăn tủ của domain này còn "chìa khoá mới" -> dùng luôn

    var loginLock = GetLoginLock(domain);   // Lấy đúng "khoá chờ" của RIÊNG domain này
    await loginLock.WaitAsync(ct);
    try
    {
        if (_tokensByDomain.TryGetValue(domain, out cached) && DateTime.UtcNow < cached.ExpiredAtUtc)
            return cached;  // Kiểm tra lại - có thể ai đó vừa login xong lúc mình chờ

        await LoginAsync(domain, ct);   // Chỉ khi thực sự cần mới đăng nhập
        return _tokensByDomain[domain];
    }
    finally { loginLock.Release(); }
}
```

**Vì sao mỗi domain có 1 "khoá chờ" (`SemaphoreSlim`) riêng, không dùng
chung 1 khoá cho tất cả?** Nếu dùng chung 1 khoá: khi nhà hàng A đang đăng
nhập, nhà hàng B dù token còn hạn cũng phải **xếp hàng chờ** A xong mới được
xử lý tiếp — điều này **phá hỏng mục tiêu đa luồng** (2 nhà hàng phải chạy
độc lập). Mỗi domain có khoá riêng đảm bảo: nhà hàng A đăng nhập không ảnh
hưởng gì tới nhà hàng B.

### 4.4. `Webhooks/WebhookEventEnvelope.cs` - Thêm 1 thông tin bắt buộc: `Domain`

```csharp
public class WebhookEventEnvelope
{
    public string? Domain { get; set; }   // MỚI: bắt buộc, để biết "sự kiện này của nhà hàng nào"
    public string? EventType { get; set; }
    public CukcukEntityType EntityType { get; set; }
    public string? EntityId { get; set; }
    ...
}
```

Hàm `ParseBestEffort()` thử tìm `Domain` qua nhiều tên field khả dĩ
(`Domain`, `DomainName`, `TenantDomain`...) — cùng logic "đoán best-effort"
đã áp dụng cho các field khác, vì tài liệu CUKCUK không công bố chính xác
100% tên field.

### 4.5. `Controllers/WebhooksController.cs` - Thêm bước "kiểm tra chứng minh thư nhà hàng"

```csharp
if (string.IsNullOrWhiteSpace(envelope.Domain))
{
    // Không biết đây là nhà hàng nào -> KHÔNG THỂ xử lý tiếp (không biết
    // dùng AppID/SecretKey nào để gọi lại CUKCUK) -> từ chối ngay (400),
    // nhưng VẪN GHI LOG để không mất dấu vết.
    ...
    return BadRequest(...);
}
```

Đây là điểm khác biệt so với bản 1-nhà-hàng: **`Domain` giờ là điều kiện bắt
buộc** để chấp nhận request — vì không có nó, hệ thống hoàn toàn "mù", không
biết tra cứu cấu hình của ai.

### 4.6. `Services/WebhookProcessingWorker.cs` - Trái tim của "đa luồng theo nhà hàng"

Đây là file **quan trọng nhất** để hiểu cơ chế đa luồng. Đi từng phần:

```csharp
private readonly ConcurrentDictionary<string, Channel<WebhookEventEnvelope>> _domainQueues = new();
private readonly ConcurrentDictionary<string, Lazy<Task>> _domainWorkers = new();
```

- `_domainQueues`: mỗi nhà hàng có **1 hàng đợi riêng** (giống mỗi nhà hàng
  có 1 "khay đựng đơn" riêng trong bếp).
- `_domainWorkers`: mỗi nhà hàng có **1 "đầu bếp" (Task) riêng** đang chạy,
  liên tục lấy đơn từ khay riêng của mình ra nấu.

```csharp
protected override async Task ExecuteAsync(CancellationToken stoppingToken)
{
    // Vòng lặp CHÍNH - đóng vai trò "người điều phối" (dispatcher)
    await foreach (var envelope in _inboundQueue.ReadAllAsync(stoppingToken))
    {
        string domain = envelope.Domain ?? "_unknown";

        // Lấy (hoặc tạo mới nếu chưa có) hàng đợi riêng của nhà hàng này
        var domainQueue = _domainQueues.GetOrAdd(domain, _ =>
            Channel.CreateUnbounded<WebhookEventEnvelope>(...));

        // Đảm bảo nhà hàng này ĐÃ CÓ "đầu bếp" (Task) đang chạy, xử lý riêng
        // hàng đợi của nó. Nếu chưa có, TẠO MỚI ngay lúc này (lazy - chỉ tạo
        // khi thực sự cần, không tạo sẵn hàng loạt cho mọi nhà hàng).
        var workerLazy = _domainWorkers.GetOrAdd(domain, d => new Lazy<Task>(
            () => Task.Run(() => ProcessDomainLoopAsync(d, domainQueue, stoppingToken)),
            LazyThreadSafetyMode.ExecutionAndPublication));
        _ = workerLazy.Value;  // "Kích hoạt" Task chạy (nếu chưa chạy)

        // Bỏ sự kiện vào đúng khay của nhà hàng đó
        await domainQueue.Writer.WriteAsync(envelope, stoppingToken);
    }
}
```

**Ví dụ cụ thể để dễ hình dung**: giả sử có 3 sự kiện đến liên tiếp: `(A,
đơn 1)`, `(B, đơn 1)`, `(A, đơn 2)`.

1. Sự kiện `(A, đơn 1)` đến → chưa có khay/đầu bếp cho A → **tạo khay A +
   đầu bếp A**, bỏ đơn 1 vào khay A.
2. Sự kiện `(B, đơn 1)` đến → chưa có khay/đầu bếp cho B → **tạo khay B +
   đầu bếp B** (chạy **song song**, không chờ đầu bếp A), bỏ đơn 1 vào khay B.
3. Sự kiện `(A, đơn 2)` đến → khay A và đầu bếp A **đã có sẵn** → chỉ cần bỏ
   đơn 2 vào khay A (đầu bếp A sẽ tự lấy ra nấu sau khi xong đơn 1).

→ Đầu bếp A và đầu bếp B **nấu đồng thời**, nhưng đầu bếp A luôn nấu **đơn 1
xong rồi mới tới đơn 2** (không nấu 2 đơn cùng lúc, tránh lộn xộn nguyên
liệu của cùng 1 đơn).

```csharp
private async Task ProcessDomainLoopAsync(
    string domain, Channel<WebhookEventEnvelope> queue, CancellationToken stoppingToken)
{
    // "Đầu bếp" của 1 nhà hàng: lấy đơn ra XỬ LÝ TUẦN TỰ, không vội, không
    // làm gì khác ngoài lo cho nhà hàng của mình.
    await foreach (var envelope in queue.Reader.ReadAllAsync(stoppingToken))
    {
        await ProcessOneEventAsync(domain, envelope, stoppingToken);
    }
}
```

**Tại sao dùng `Lazy<Task>` với `LazyThreadSafetyMode.ExecutionAndPublication`
thay vì tạo Task đơn giản?** Đây là 1 chi tiết kỹ thuật quan trọng để đảm bảo
**đúng 1 đầu bếp cho mỗi nhà hàng, không bao giờ 2**. `Lazy<T>` đảm bảo dù
đoạn code "tạo Task" có vô tình được gọi nhiều lần (về mặt lý thuyết), việc
**thực sự khởi tạo chỉ chạy đúng 1 lần** — tránh trường hợp hiếm gặp nhưng
nguy hiểm: 2 đầu bếp cùng đọc từ 1 khay, tranh giành/xử lý sai thứ tự.

### 4.7. `Controllers/RestaurantsController.cs` - "Quầy lễ tân" đăng ký nhà hàng mới

```csharp
[HttpPost]
public async Task<IActionResult> Create([FromBody] RestaurantConfigDto dto, CancellationToken ct)
{
    ...
    var entity = new RestaurantConfigEntity
    {
        Domain = dto.Domain,
        AppID = dto.AppID,
        SecretKey = _secretProtector.Protect(dto.SecretKey), // Mã hoá trước khi lưu
        ...
    };
    _db.RestaurantConfigs.Add(entity);
    await _db.SaveChangesAsync(ct);
    ...
}
```

Đây là **cách duy nhất** để thêm 1 nhà hàng mới vào hệ thống (không còn sửa
file `appsettings.json` như trước). Gọi `POST /api/restaurants` với thông
tin nhà hàng mới, hệ thống lưu vào DB — **không cần khởi động lại ứng dụng**,
webhook của nhà hàng mới có thể hoạt động ngay khi cấu hình được lưu.

---

## 5. Luồng dữ liệu đầy đủ - ví dụ 2 nhà hàng cùng lúc

Giả sử **Nhà hàng A** và **Nhà hàng B** gửi webhook gần như đồng thời:

```
[T+0ms]  Webhook A đến -> WebhooksController nhận -> ghi log -> enqueue -> trả 202
[T+2ms]  Webhook B đến -> WebhooksController nhận -> ghi log -> enqueue -> trả 202
         (2 request HTTP này xử lý ĐỘC LẬP, ASP.NET Core tự xử lý song song)

[T+5ms]  Dispatcher lấy sự kiện A ra -> tạo khay A + đầu bếp A -> bỏ vào khay A
[T+6ms]  Dispatcher lấy sự kiện B ra -> tạo khay B + đầu bếp B -> bỏ vào khay B

[T+7ms]  Đầu bếp A bắt đầu xử lý sự kiện A (SONG SONG với đầu bếp B)
[T+7ms]  Đầu bếp B bắt đầu xử lý sự kiện B (SONG SONG với đầu bếp A)

         Đầu bếp A:                          Đầu bếp B:
         - RestaurantConfigProvider tra       - RestaurantConfigProvider tra
           cấu hình Domain=A                    cấu hình Domain=B
         - CukcukApiService dùng token         - CukcukApiService dùng token
           RIÊNG của A (đăng nhập nếu cần)       RIÊNG của B (đăng nhập nếu cần)
         - Gọi CUKCUK lấy dữ liệu A            - Gọi CUKCUK lấy dữ liệu B
         - Ghi vào SQL Server (Domain='A')     - Ghi vào SQL Server (Domain='B')

[T+400ms] Đầu bếp A xong, quay lại "ngủ chờ" sự kiện tiếp theo của A
[T+380ms] Đầu bếp B xong, quay lại "ngủ chờ" sự kiện tiếp theo của B
```

**Quan sát quan trọng**: A và B hoàn thành ở 2 thời điểm khác nhau (400ms vs
380ms) vì chúng **không hề chờ nhau** — nếu nhà hàng A có nhiều dữ liệu hơn
(chậm hơn), nhà hàng B **không hề bị ảnh hưởng**.

---

## 6. Bảo mật: API Key + Mã hoá SecretKey

### 6.1. Vấn đề cần giải quyết

`RestaurantsController` (đăng ký nhà hàng) và `DiagnosticsController` (test
đăng nhập) đều là các cửa **rất nhạy cảm** — ai gọi được vào đó có thể đọc/
ghi `SecretKey` của mọi nhà hàng, tương đương nắm được "chìa khoá" gọi API
thay mặt bất kỳ nhà hàng nào. Cần 2 lớp bảo vệ.

### 6.2. Lớp 1: `Security/AdminApiKeyFilter.cs` - "Người gác cổng"

```csharp
public async Task OnActionExecutionAsync(ActionExecutingContext context, ActionExecutionDelegate next)
{
    string? configuredKey = _configuration["AdminApi:ApiKey"];

    if (string.IsNullOrWhiteSpace(configuredKey))
    {
        // FAIL-CLOSED: quên cấu hình key -> TỪ CHỐI TẤT CẢ, không phải mở toang
        context.Result = new ObjectResult(...) { StatusCode = 503 };
        return;
    }

    string providedKey = context.HttpContext.Request.Headers[HeaderName].ToString();
    if (string.IsNullOrEmpty(providedKey) || !SecureEquals(providedKey, configuredKey))
    {
        context.Result = new UnauthorizedObjectResult(...);
        return;
    }

    await next();  // Chỉ khi ĐÚNG key mới cho action thật sự chạy
}
```

Đây gọi là **Action Filter** — 1 đoạn code chạy **trước** khi Controller
thực sự xử lý request, giống như "người gác cổng" kiểm tra thẻ ra vào trước
khi cho khách vào bên trong. Attribute `[ServiceFilter(typeof(AdminApiKeyFilter))]`
gắn trên `RestaurantsController` là cách "thuê người gác cổng này đứng trước
cửa" đó.

**"Fail-closed" là gì, tại sao quan trọng?** Đây là 1 nguyên tắc thiết kế an
toàn: khi có lỗi/thiếu sót trong cấu hình, hệ thống nên **nghiêng về phía từ
chối** (đóng cửa) thay vì **nghiêng về phía cho qua** (mở cửa). Nếu code lỡ
viết ngược lại ("quên cấu hình key thì... cho qua luôn"), chỉ cần 1 sơ suất
quên cấu hình là vô tình mở toang cửa cho bất kỳ ai.

### 6.3. Lớp 2: `Security/SecretProtector.cs` - "Két sắt" cho SecretKey

```csharp
public class SecretProtector
{
    private readonly IDataProtector _protector;

    public SecretProtector(IDataProtectionProvider provider)
    {
        _protector = provider.CreateProtector("CukcukWebhookApi.RestaurantConfig.SecretKey.v1");
    }

    public string Protect(string plainSecretKey) => _protector.Protect(plainSecretKey);
    public string Unprotect(string protectedSecretKey) => _protector.Unprotect(protectedSecretKey);
}
```

`IDataProtector` là 1 công cụ **có sẵn trong .NET** (không cần cài thêm gì)
để mã hoá/giải mã dữ liệu 1 cách an toàn, tự quản lý khoá mã hoá phía sau
hậu trường. Hãy hình dung nó như 1 "két sắt" — bạn bỏ `SecretKey` gốc vào,
nó trả lại 1 chuỗi mã hoá vô nghĩa để lưu vào DB; khi cần dùng lại, đưa chuỗi
mã hoá đó vào két, nó trả lại đúng giá trị gốc.

**Lợi ích thực tế**: nếu ai đó copy được file backup Database, hoặc dùng
công cụ quản trị SQL truy cập trực tiếp vào bảng `RestaurantConfigs`, cột
`SecretKey` họ nhìn thấy là **chuỗi mã hoá vô nghĩa**, không thể dùng ngay để
giả mạo gọi API CUKCUK thay mặt nhà hàng đó.

---

## 7. Hiệu năng và khả năng chịu tải

_(Tóm tắt ngắn gọn - đã phân tích chi tiết ở lần trao đổi trước với số liệu
14 quầy/200-300 đơn mỗi quầy/ngày)_

Nhờ mô hình **"đa luồng theo nhà hàng"** (mục 4.6), hệ thống tự động mở rộng
khả năng xử lý theo **số lượng nhà hàng đang hoạt động cùng lúc** — 14 nhà
hàng gửi webhook đồng thời sẽ có **14 "đầu bếp" chạy song song**, thay vì
chỉ 1 đầu bếp duy nhất xử lý lần lượt (bản thiết kế cũ trước khi có
multi-tenant). Đây chính là điểm cộng lớn của việc chuyển sang kiến trúc
multi-tenant: khả năng chịu tải tăng lên **tự nhiên theo số nhà hàng**, không
cần cấu hình thêm gì.

---

## 8. Phần mở rộng: Tích hợp Cyber

### 8.1. Vì sao Cyber cần cách tiếp cận khác CUKCUK lúc đầu?

Với CUKCUK, có tài liệu (dù chưa đầy đủ) mô tả cách xây `SignatureInfo`. Với
Cyber, ban đầu chỉ có tài liệu **đăng nhập** (`CyberLogin`), không có tài
liệu **xác thực webhook**. Ban đầu đã thử hướng "dùng luôn `CyberToken`
(token đăng nhập) để xác thực webhook đến" — nhưng đây là hướng **không
chuẩn** (đã phân tích rủi ro), nên chuyển sang xây dựng theo **mô hình bảo
mật webhook chuẩn ngành** (giống Stripe/GitHub/Shopify).

### 8.2. `CyberApiService.cs` - Giống hệt logic `CukcukApiService` (bản đơn giản, 1 tài khoản)

Cùng nguyên lý: cache token trong bộ nhớ, tự đăng nhập lại khi hết hạn, khoá
chờ (`SemaphoreSlim`) để không login trùng lặp. Khác biệt: `CyberApiService`
hiện chỉ phục vụ **1 tài khoản tích hợp** (chưa multi-tenant như CUKCUK), và
có thêm hàm `ExtractTokenBestEffort()` — thử đoán nhiều tên field chứa token
trong response, vì tài liệu Cyber không công bố cấu trúc response.

### 8.3. Mô hình chữ ký HMAC chuẩn ngành (`WebhookSignatureVerifier.cs`)

Đây là phần **quan trọng nhất** của gói Cyber, và là kiến thức áp dụng được
cho **mọi webhook trong tương lai**, không riêng gì Cyber.

**Ý tưởng cốt lõi**: thay vì gửi kèm 1 "mật khẩu" cố định (dễ bị lộ khi
sniff mạng, dùng lại được mãi mãi nếu bị đánh cắp), bên gửi **ký (sign)**
toàn bộ nội dung request bằng 1 công thức mật mã, bên nhận **tính lại đúng
công thức đó** và so sánh — chỉ ai biết `secret` chung mới tính ra đúng chữ
ký.

```
Header: X-Webhook-Signature: t=1721600000,v1=5257a869e7bfe25...
                              │              │
                          timestamp      chữ ký HMAC-SHA256
```

**Công thức tính chữ ký**:

```
chữ_ký = HMAC-SHA256(secret, "{timestamp}.{nội_dung_body}")
```

**Tại sao ghép `timestamp` VÀO TRONG nội dung được ký, thay vì để nó là 1
header riêng không được ký?**

Hãy tưởng tượng kẻ tấn công **chặn được 1 request hợp lệ** trên đường truyền
(dù không biết `secret`). Nếu `timestamp` KHÔNG nằm trong nội dung được ký:

- Kẻ tấn công giữ nguyên `body` + `chữ ký` (vẫn đúng, vì không đổi gì)
- Chỉ sửa `timestamp` thành "bây giờ"
- Gửi lại request này **1 tháng sau** — server vẫn thấy chữ ký khớp (vì chữ
  ký không phụ thuộc timestamp) và **chấp nhận lại 1 sự kiện cũ** → đây là
  **replay attack**

Nếu `timestamp` NẰM TRONG nội dung được ký: sửa `timestamp` sẽ làm câu
`"{timestamp}.{body}"` thay đổi → chữ ký tính lại ra khác hẳn → **chữ ký cũ
ngay lập tức trở nên vô hiệu**. Kẻ tấn công không có `secret` nên không thể
tính lại chữ ký đúng cho `timestamp` mới. Server còn kiểm tra thêm: nếu
`timestamp` cách quá xa "bây giờ" (quá 5 phút), từ chối luôn — giới hạn "cửa
sổ" mà 1 request có thể bị replay dù có chặn được.

```csharp
private static bool ConstantTimeEquals(string a, string b)
{
    ...
    return CryptographicOperations.FixedTimeEquals(bytesA, bytesB);
}
```

**Vì sao không dùng `a == b` (so sánh chuỗi bình thường) để kiểm tra chữ
ký?** Vì `==` so sánh **dừng ngay khi gặp ký tự đầu tiên khác nhau** — thời
gian so sánh phụ thuộc vào việc chuỗi giống nhau bao nhiêu ký tự đầu. Kẻ tấn
công tinh vi có thể **đo thời gian phản hồi** của server, thử dần từng ký
tự: ký tự nào làm server phản hồi **chậm hơn 1 chút** (do so sánh đi được xa
hơn trước khi phát hiện sai) chính là ký tự đúng — dần dần dò ra được cả chữ
ký mà không cần biết `secret`. Đây gọi là **timing attack**.
`CryptographicOperations.FixedTimeEquals` so sánh **luôn mất đúng 1 khoảng
thời gian cố định**, bất kể chuỗi giống nhau bao nhiêu ký tự đầu — không để
lộ thông tin gì qua "thời gian phản hồi".

### 8.4. `WebhookIdempotencyStore.cs` - Chống xử lý "1 đơn hàng bị nấu 2 lần"

```csharp
public bool TryMarkAsProcessing(string eventId)
{
    bool isFirstTime = false;
    _seenEventIds.AddOrUpdate(
        eventId,
        addValueFactory: _ => { isFirstTime = true; return now; },
        updateValueFactory: (_, existing) => existing);
    return isFirstTime;
}
```

**Bối cảnh**: hầu hết hệ thống webhook (kể cả Cyber, CUKCUK) hoạt động theo
kiểu **"giao ít nhất 1 lần"** — nếu không nhận được phản hồi thành công kịp
lúc (mạng chậm, server bận), họ **gửi lại**. Nếu không xử lý, cùng 1 sự kiện
(VD "đơn hàng X thanh toán") có thể bị xử lý 2-3 lần.

`AddOrUpdate` là 1 thao tác **atomic** (không thể bị "chen ngang" giữa
chừng) của `ConcurrentDictionary`: nó tự quyết định "đây có phải lần đầu
tiên thấy `eventId` này không" 1 cách an toàn, kể cả khi 2 request trùng lặp
đến gần như đúng cùng 1 khoảnh khắc.

### 8.5. `RequireValidWebhookSignatureFilter.cs` - Ráp tất cả lại thành 1 attribute

```csharp
[ApiController]
[Route("api/webhooks/cyber")]
[ServiceFilter(typeof(RequireValidWebhookSignatureFilter))]  // <- Chỉ cần dòng này
public class CyberWebhooksController : ControllerBase
{
    [HttpPost]
    public async Task<IActionResult> ReceiveEvent(CancellationToken ct)
    {
        // Code ở đây CHỈ CHẠY khi đã qua đủ: xác thực chữ ký + timestamp hợp lệ
        // + (nếu có Event Id) chưa từng xử lý trước đó.
        ...
    }
}
```

Đây là ví dụ thực tế của khái niệm **Action Filter** đã nói ở mục 6.2 —
1 đoạn code kiểm tra chạy TRƯỚC controller thật, có thể **chặn** request lại
(không cho `ReceiveEvent()` chạy) nếu phát hiện vấn đề (thiếu chữ ký, chữ ký
sai, request quá cũ, trùng lặp...).

### 8.6. So sánh 2 mô hình xác thực đang tồn tại song song

|                  | CUKCUK (`WebhooksController`)                                             | Cyber (`CyberWebhooksController`)                                        |
| ---------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| Cơ chế           | Shared secret cố định (`X-Cukcuk-Secret`), so sánh trực tiếp              | Chữ ký HMAC + timestamp (`X-Webhook-Signature`)                          |
| Chống replay     | Không có                                                                  | Có (timestamp trong chữ ký)                                              |
| Chống trùng lặp  | Không có (chưa cần vì volume thấp hơn lúc thiết kế ban đầu)               | Có (`WebhookIdempotencyStore`)                                           |
| Vì sao khác nhau | Tài liệu CUKCUK không mô tả cơ chế webhook, dùng tạm cơ chế đơn giản nhất | Được xây theo chuẩn ngành ngay từ đầu, sau khi rút kinh nghiệm từ CUKCUK |

**Gợi ý cho tương lai**: có thể nâng cấp `WebhooksController` (CUKCUK) lên
dùng chung `RequireValidWebhookSignatureFilter` giống Cyber, để đồng bộ hoá
mức độ bảo mật giữa 2 nguồn webhook — có thể làm khi cần.

---

## 9. Tổng kết khái niệm quan trọng

| Khái niệm                                 | Giải thích ngắn gọn                                                                       | File tiêu biểu                                                  |
| ----------------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| **Multi-tenant**                          | 1 hệ thống, nhiều "khách thuê" (nhà hàng), dữ liệu/cấu hình tách biệt                     | `RestaurantConfigEntity.cs`                                     |
| **Domain-partitioned concurrency**        | Chia hàng đợi theo khoá (Domain), mỗi khoá xử lý tuần tự nhưng các khoá chạy song song    | `WebhookProcessingWorker.cs`                                    |
| **ConcurrentDictionary**                  | Cấu trúc dữ liệu kiểu "tủ nhiều ngăn", an toàn khi nhiều luồng dùng chung                 | `CukcukApiService.cs`                                           |
| **IDbContextFactory**                     | Cho phép Singleton tự tạo DbContext ngắn hạn, an toàn đa luồng                            | `RestaurantConfigProvider.cs`                                   |
| **Action Filter**                         | Đoạn code chạy trước Controller thật, có thể chặn request                                 | `AdminApiKeyFilter.cs`, `RequireValidWebhookSignatureFilter.cs` |
| **Fail-closed**                           | Khi lỗi/thiếu cấu hình, nghiêng về từ chối thay vì cho qua                                | `AdminApiKeyFilter.cs`                                          |
| **Data Protection API**                   | Công cụ mã hoá/giải mã có sẵn của .NET, không cần tự quản lý khoá                         | `SecretProtector.cs`                                            |
| **HMAC signature**                        | Chữ ký mật mã chứng minh "chỉ ai biết secret mới tạo ra được"                             | `WebhookSignatureVerifier.cs`                                   |
| **Replay attack / chống replay**          | Tấn công gửi lại request cũ đã chặn được; chống bằng timestamp trong chữ ký               | `WebhookSignatureVerifier.cs`                                   |
| **Timing attack / constant-time compare** | Tấn công đo thời gian phản hồi để dò dữ liệu bí mật; chống bằng so sánh thời gian cố định | `WebhookSignatureVerifier.cs`                                   |
| **Idempotency**                           | Xử lý lại nhiều lần vẫn cho đúng 1 kết quả, không bị nhân đôi tác dụng phụ                | `WebhookIdempotencyStore.cs`                                    |

### Câu hỏi tự kiểm tra

1. Nếu 2 nhà hàng A và B cùng gửi webhook 1 lúc, nhà hàng A xử lý chậm (do
   nhiều dữ liệu) — nhà hàng B có bị ảnh hưởng không? Vì sao?

   > _Không - vì mỗi nhà hàng có "đầu bếp" (luồng xử lý) riêng, chạy độc
   > lập. A chậm chỉ làm A chậm, không "kéo theo" B._

2. Tại sao `SecretKey` phải mã hoá trước khi lưu DB, trong khi hệ thống vẫn
   cần dùng đúng giá trị gốc để gọi API CUKCUK/Cyber?

   > _Vì mã hoá bảo vệ dữ liệu KHI Ở TRẠNG THÁI LƯU TRỮ (ai đó truy cập
   > thẳng vào DB không đọc được) - còn khi CẦN DÙNG, hệ thống tự giải mã
   > lại (`RestaurantConfigProvider`), 2 việc này không mâu thuẫn nhau._

3. Vì sao chữ ký webhook phải ghép `timestamp` vào trong nội dung được ký,
   thay vì để `timestamp` ở 1 header riêng không được ký?
   > _Vì nếu tách riêng, kẻ tấn công có thể giữ nguyên chữ ký cũ (hợp lệ),
   > chỉ sửa timestamp thành "mới" để "hồi sinh" lại 1 request cũ đã bị
   > chặn (replay attack). Ghép chung khiến sửa timestamp = chữ ký sai ngay._

---

_Hết tài liệu. Đây là bản giải thích cho trạng thái hệ thống hiện tại
(multi-tenant + bảo mật + Cyber). Nếu hệ thống tiếp tục thay đổi (VD hoàn
thiện luồng xử lý nghiệp vụ Cyber), tài liệu này nên được cập nhật lại theo._

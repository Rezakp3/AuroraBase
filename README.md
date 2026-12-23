<div align="center">

# 🌟 AuroraBase

### Enterprise .NET 9 Web API Boilerplate (Clean Architecture + CQRS + OTP/JWT)

[![.NET Version](https://img.shields.io/badge/.NET-9.0-512BD4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/)
[![C# Version](https://img.shields.io/badge/C%23-13.0-239120?style=for-the-badge&logo=c-sharp)](https://learn.microsoft.com/dotnet/csharp/)
[![EF Core](https://img.shields.io/badge/EF%20Core-9.0-512BD4?style=for-the-badge)](https://learn.microsoft.com/ef/core/)
[![Documentation](https://img.shields.io/badge/Docs-mdBook-blue?style=for-the-badge&logo=gitbook)](https://rezakp3.github.io/AuroraBase/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**AuroraBase** یک بویلرپلیت پیشرفته و آماده برای توسعه وب‌سرویس‌های سازمانی (Enterprise) است که با تمرکز بر **Clean Architecture**، **Pure CQRS**، **HybridCache**، **OTP Authentication**، **JWT Management** و استانداردهای مدرن دات‌نت طراحی شده است.

[📖 **مشاهده کتابچه مستندات کامل آنلاین (mdBook)**](https://rezakp3.github.io/AuroraBase/)

</div>

---

## 📚 فهرست مطالب

- [معرفی پروژه](#-معرفی-پروژه)
- [ویژگی‌های کلیدی](#-ویژگیهای-کلیدی)
- [کتابچه مستندات رسمی](#-کتابچه-مستندات-رسمی)
- [معماری و جریان وابستگی](#️-معماری-و-جریان-وابستگی)
- [جریان پردازش درخواست (CQRS Request Flow)](#-جریان-پردازش-درخواست-cqrs-request-flow)
- [ساختار پروژه](#-ساختار-پروژه)
- [شروع سریع](#-شروع-سریع)
- [راهنمای کامل ماژول‌ها و نحوه استفاده](#-راهنمای-کامل-ماژولها-و-نحوه-استفاده)
  - [Aurora.Cache و کشینگ خودکار](#1-auroracache--کشینگ-هوشمند-و-پایپلاین-mediatr)
  - [امنیت و توکن بلک‌لیست](#2-jwt-token-management--مدیریت-بلکلیست)
  - [Dual Pagination (Offset/Cursor)](#3-pagination--راهنمای-پیجینگ)
  - [احراز هویت پیامکی (OTP Flow)](#4-otp-authentication-flow)
  - [Aurora.Logger (ردیابی خط لاگ)](#5-auroralogger--لاگینگ-ساختاریافته)
  - [الگوی Query Extensions](#6-query-extensions--جایگزین-ریپازیتوری)
- [نمونه قرارداد API](#-نمونه-قرارداد-api)
- [مشارکت](#-مشارکت)
- [License](#-license)

---

## 📖 معرفی پروژه

در توسعه نرم‌افزارهای مدرن سازمانی، استفاده از ریپازیتوری‌های جنریک روی ORMهای پیشرفته‌ای مثل EF Core باعث افت کارایی و مخفی شدن قابلیت‌های مدرن دیتابیس می‌شود. **AuroraBase** این لایه‌های اضافه را کنار زده و معماری را به بالاترین سطح چابکی رسانده است:

- **معماری تمیز بدون Overhead:** حذف Repository و Unit of Work به نفع استفاده مستقیم از `IApplicationDbContext`.
- **تفکیک کامل خواندن و نوشتن (CQRS):** سرعت خیره‌کننده در خواندن با `AsNoTracking` و پروژکشن مستقیم روی DTOها.
- **کشینگ مدرن با HybridCache:** ترکیب کش رم و ردیس، محافظت در برابر Cache Stampede و کش خودکار در MediatR.
- **امنیت در سطح سازمانی:** بلک‌لیست سریع توکن‌های ابطال‌شده در ورودی پایپ‌لاین و ثبت نام امن با رمز یکبارمصرف (OTP).

---

## 📖 کتابچه مستندات رسمی

پروژه دارای یک مستندات آنلاین جامع ۲۷ صفحه‌ای (مشابه مستندات تلگرام) با توضیحات ریزبه‌ریز، کدهای C# و دیاگرام‌های گرافیکی است:

👉 **[ورود به کتابچه مستندات AuroraBase](https://rezakp3.github.io/AuroraBase/)**

---

## ✨ ویژگی‌های کلیدی

- ✅ **Clean Architecture & Dependency Inversion** (وابستگی مستقیم به قرارداد `IApplicationDbContext`)
- ✅ **Pure CQRS + MediatR** (بدون پاس‌کاری اضافه بین ریپازیتوری‌ها)
- ✅ **Automatic Pipeline Caching** (کش هوشمند کوئری‌ها فقط با اینترفیس `ICacheableQuery`)
- ✅ **OTP Authentication** (ورود و ثبت‌نام با پیامک و رمز یک‌بارمصرف)
- ✅ **Secure JWT Lifecycle** (چرخش ایمن Refresh Token و بررسی کلید حداقل ۲۵۶ بیتی)
- ✅ **Ultra-Fast Token Blacklist** (میدل‌ویر رد توکن‌های باطل‌شده قبل از Authorization)
- ✅ **Aurora.Cache** (پشتیبانی از `HybridCache` در .NET 9 با سیستم تگ‌گذاری)
- ✅ **Aurora.Logger** (لاگ ساختاریافته Serilog با ردیابی خودکار Caller و سانسور کلمات حساس)
- ✅ **Dual Pagination Engine** (صفحه‌بندی Offset سنتی + Keyset/Cursor برای داده‌های سنگین)
- ✅ **Central Package Management (CPM)** (مدیریت متمرکز نسخه‌ها در `Directory.Packages.props`)

---

## 🏛️ معماری و جریان وابستگی

```mermaid
graph TD
    Api[Api / Web Layer] --> Application[Application / CQRS UseCases]
    Application --> Core[Core / Domain Entities]
    Infrastructure[Infrastructure / Persistence & DB] --> Application
    Infrastructure --> Core
    Api --> Infrastructure

    subgraph Independent Modules
      Cache[Aurora.Cache]
      Jwt[Aurora.Jwt]
      Logger[Aurora.Logger]
      Captcha[Aurora.Captcha]
    end

    Application -. uses .-> Cache
    Application -. uses .-> Jwt
    Api -. uses .-> Logger
    Api -. uses .-> Jwt
```

> 📖 **مطالعه بیشتر:** [فصل ۲: انتزاع دیتابیس با IApplicationDbContext](https://rezakp3.github.io/AuroraBase/2-architecture/dbcontext-abstraction.html)

---

## 🔄 جریان پردازش درخواست (CQRS Request Flow)

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant Controller as ApiController
    participant MediatR as MediatR Pipeline
    participant Cache as HybridCache
    participant Handler as Query/Command Handler
    participant DB as IApplicationDbContext

    Client->>Controller: HTTP Request (JSON)
    Controller->>MediatR: Send(Request)
    
    opt Is Cacheable Query?
        MediatR->>Cache: Check CacheKey
        alt Cache Hit
            Cache-->>Controller: Return Cached DTO
            Controller-->>Client: 200 OK (from Cache)
        end
    end

    MediatR->>Handler: Handle(Request, CancellationToken)
    Handler->>DB: LINQ Query (AsNoTracking) or SaveChangesAsync
    DB-->>Handler: Entity / Projected DTO
    
    opt Has Cache Invalidation?
        Handler->>Cache: RemoveByTagAsync(tag)
    end

    Handler-->>Controller: ApiResult<T>
    Controller-->>Client: 200 / 201 / 400 / 404 Response
```

> 📖 **مطالعه بیشتر:** [فصل ۲: الگوی CQRS و چرخه حیات درخواست](https://rezakp3.github.io/AuroraBase/2-architecture/cqrs-mediatr.html)

---

## 📂 ساختار پروژه

```text
AuroraBase/
├── Api/                          # کنترلرها، میدل‌ویرها و تنظیمات استارتاپ
├── Application/                  # لاجیک کسب‌وکار (CQRS Handlers، DTOs، Behaviors)
├── Core/                         # انتیتی‌های دامنه و قراردادهای پایه
├── Infrastructure/               # کانتکست EF Core، پیکربندی ایندکس‌ها، اینترسپتورها
├── Aurora.Cache/                 # ماژول مستقل کش با HybridCache و سیستم Tag
├── Aurora.Jwt/                   # مدیریت Access/Refresh Token و میدل‌ویر بلک‌لیست
├── Aurora.Logger/                # لاگینگ ساختاریافته Serilog با ثبت خودکار Caller
├── Aurora.Captcha/               # تولید کپچای امن و چندنخی با Random.Shared
├── Utils/                        # هلپرهای عمومی رشته، تایپ و اکستنشن‌ها
├── docs/                         # سورس کدهای کتابچه مستندات آنلاین (mdBook)
└── Directory.Packages.props      # مدیریت متمرکز نسخه‌های تمام پکیج‌های NuGet
```

---

## 🚀 شروع سریع

### پیش‌نیازها
- .NET SDK 9.0 (یا 8.0)
- SQL Server (یا LocalDB / Docker)
- Redis (اختیاری برای L2 Cache)

### ۱) کلون و تنظیم کانکشن‌استرینگ
```bash
git clone https://github.com/Rezakp3/AuroraBase.git
cd AuroraBase
```
کانکشن‌استرینگ را در `Api/appsettings.json` تنظیم کنید.

### ۲) اجرای Migration و اجرای پروژه
```bash
dotnet ef database update --project Infrastructure --startup-project Api
cd Api
dotnet run
```
محیط Swagger در دسترس خواهد بود: `https://localhost:7001/swagger`

> 📖 **راهنمای گام‌به‌گام نصب و استقرار:** [فصل ۱: راه‌اندازی اولیه و مایگریشن‌ها](https://rezakp3.github.io/AuroraBase/1-introduction/quickstart.html)

---

## 🧩 راهنمای ماژول‌ها و پیاده‌سازی‌ها

### ۱) Aurora.Cache — کشینگ هوشمند و پایپ‌لاین MediatR

دیگر نیازی به نوشتن دستی لاجیک کش داخل هندلرها نیست! فقط کافیست به کوئری خود اینترفیس `ICacheableQuery` بدهید:

```csharp
// فقط کلید و زمان انقضا را مشخص کنید
public record GetUserRolesQuery(long UserId) : ICacheableQuery<List<RoleDto>>
{
    public string CacheKey => $"user:{UserId}:roles";
    public TimeSpan? Expiration => TimeSpan.FromMinutes(15);
}
```
پایپ‌لاین MediatR قبل از اینکه کوئری به دیتابیس برسد، کش را بررسی کرده و در صورت وجود دیتا، پاسخ را بدون درگیر کردن دیتابیس برمی‌گرداند.

> 📖 **مطالعه بیشتر:** [فصل ۴: معماری HybridCache و کش خودکار](https://rezakp3.github.io/AuroraBase/4-modules/cache.html)

---

### ۲) JWT Token Management — امنیت و بلک‌لیست

در AuroraBase ابطال توکن‌ها (Logout) با سرعت در سطح رم چک می‌شود:

```mermaid
graph LR
    Req[Incoming HTTP Request] --> Auth[UseAuthentication]
    Auth --> Blacklist{JwtBlocklistMiddleware}
    Blacklist -- Token Revoked? --> 401[401 Unauthorized]
    Blacklist -- Token Valid --> Authorize[UseAuthorization]
    Authorize --> Endpoint[Controller Action]
```

- **بررسی قبل از مجوزدهی:** میدل‌ویر `JwtBlocklist` پیش از رسیدن به `UseAuthorization` توکن باطل‌شده را متوقف می‌کند.
- **تولید ایمن رفرش توکن:** با استفاده از `RandomNumberGenerator` و کلید با طول حداقل ۲۵۶ بیت.

> 📖 **مطالعه بیشتر:** [فصل ۳: چرخه توکن‌ها و میدل‌ویر بلک‌لیست](https://rezakp3.github.io/AuroraBase/3-security/token-blacklist.html)

---

### ۳) Pagination — راهنمای پیجینگ دوگانه

- **Offset-Based:** برای جداول سبک با صفحه‌بندی مرسوم (`ApplyPageBasedPaginationAsync`)
- **Keyset/Cursor-Based:** برای فیدهای داده‌ای سنگین و Infinite Scroll بدون افت کارایی دیتابیس (`ApplyCursorBasedPaginationAsync`)

> 📖 **مقایسه عملکرد و پیاده‌سازی:** [فصل ۲: موتور پیجینگ و عملکرد O(1)](https://rezakp3.github.io/AuroraBase/2-architecture/pagination.html)

---

### ۴) OTP Authentication Flow

جریان ورود پیامکی امن با مکانیزم شمارش تلاش‌های ناموفق و انقضای موقت:

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant API as AuthController
    participant DB as Users Table
    participant Cache as HybridCache

    User->>API: 1. Request OTP (PhoneNumber)
    API->>Cache: Save OTP with TTL (e.g. 2 mins)
    API-->>User: OTP Sent via SMS

    User->>API: 2. Verify OTP (Phone + Code)
    API->>Cache: Validate Code & Check Attempts
    alt Valid Code
        API->>DB: Get or Create User & Default Roles
        API-->>User: Return AccessToken + RefreshToken
    else Invalid / Expired
        API-->>User: 400 Bad Request
    end
```

> 📖 **مطالعه بیشتر:** [فصل ۳: فلو ورود و اعتبارسنجی OTP](https://rezakp3.github.io/AuroraBase/3-security/otp-flow.html)

---

### ۵) Aurora.Logger — لاگینگ ساختاریافته

- **ردیابی خودکار Caller:** با اتریبیوت‌های کامپایلری `[CallerFilePath]` و `[CallerLineNumber]` نام فایل و خط فراخوانی‌کننده لاگ به‌صورت خودکار ثبت می‌شود.
- **سانسور خودکار داده‌های حساس:** عبارات حاوی `Password`، `Token`، `Otp` و `Secret` قبل از ثبت در Serilog سانسور می‌شوند.

> 📖 **مطالعه بیشتر:** [فصل ۴: ساختار لاگر و ماسک کردن داده‌ها](https://rezakp3.github.io/AuroraBase/4-modules/logger.html)

---

### ۶) Query Extensions — جایگزین ریپازیتوری

به جای ساخت کلاس‌های تکراری، از اکستنشن‌متدهای توسعه‌پذیر روی `DbSet` استفاده می‌کنیم:

```csharp
// خواندن تنظیمات strongly-typed با تبدیل خودکار
var jwtSettings = await context.Settings.GetByGroupAsync<JwtSettings>("JwtSettings", ct);
```

> 📖 **مطالعه بیشتر:** [فصل ۲: الگوی Query Extensions](https://rezakp3.github.io/AuroraBase/2-architecture/query-extensions.html)

---

## 🛠️ راهنمای توسعه: چطور یک فیچر جدید بسازیم؟

برای یادگیری گام‌به‌گام پیاده‌سازی یک قابلیت جدید (مثلاً موجودیت `Product`) با استفاده از دستورات، کوئری‌ها، اعتبارسنجی و کش، راهنمای کامل زیر را مطالعه فرمایید:

👉 **[آموزش قدم به قدم افزودن فیچر جدید در کتابچه مستندات](https://rezakp3.github.io/AuroraBase/6-guides/adding-new-feature.html)**

---

## 📜 License

این پروژه تحت مجوز **MIT** منتشر شده است. فایل [LICENSE](LICENSE) را مشاهده کنید.

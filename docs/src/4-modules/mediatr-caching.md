# کشینگ خودکار در MediatR

برای جلوگیری از نوشتن کدهای تکراری کش در Handlerها، **AuroraBase** از یک **MediatR Pipeline Behavior** اختصاصی برای کشینگ خودکار کوئری‌ها استفاده می‌کند.

## نحوه فعال‌سازی روی یک Query

کافیست Query مورد نظر اینترفیس `ICacheableQuery` را پیاده‌سازی کند:

```csharp
public sealed record GetSettingsQuery : IRequest<ApiResult<SettingsDto>>, ICacheableQuery
{
    public string CacheKey => "app:settings";
    public TimeSpan? Expiration => TimeSpan.FromMinutes(30);
}
```

هنگام ارسال این Query به `MediatR`، پایپ‌لاین ابتدا کش را بررسی می‌کند و تنها در صورت نبود داده، Handler اصلی را اجرا و نتیجه را ذخیره می‌کند.


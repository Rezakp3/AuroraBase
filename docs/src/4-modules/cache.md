# Aurora.Cache و HybridCache

ماژول **`Aurora.Cache`** بر پایه **HybridCache** طراحی شده است تا مزایای کش درون‌حافظه‌ای (L1 - سرعت بالا) و کش توزیع‌شده مانند Redis (L2 - اشتراک‌گذاری بین نودها) را همزمان فراهم کند.

## ویژگی‌ها

- جلوگیری از **Cache Stampede** به صورت خودکار.
- پشتیبانی از تگ‌گذاری (Tag-based Invalidation) برای پاک‌سازی گروهی کش‌ها.
- سریالایزیشن بهینه و سریع.

## نمونه استفاده

```csharp
var user = await cacheService.GetOrCreateAsync(
    $"user:{userId}",
    async ct => await context.Users.FirstOrDefaultAsync(x => x.Id == userId, ct),
    tags: ["users"],
    cancellationToken: ct);
```


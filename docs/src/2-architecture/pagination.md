# موتور صفحه‌بندی دوگانه

**AuroraBase** از دو روش استاندارد برای صفحه‌بندی داده‌ها پشتیبانی می‌کند:

1. **Offset Pagination** (`PageNumber` / `PageSize`): مناسب برای جداول مدیریتی و پنل‌های ادمین که نیاز به پرش به صفحه خاص دارند.
2. **Cursor / Keyset Pagination**: مناسب برای لیست‌های حجیم و اسکرول بی‌نهایت (Infinite Scroll) با کارایی بالا.

## نمونه استفاده از Offset Pagination

```csharp
var pagedResult = await context.Users
    .AsNoTracking()
    .OrderByDescending(x => x.CreatedAt)
    .ToPagedListAsync(request.PageNumber, request.PageSize, ct);
```

خروجی استاندارد شامل `Items`، `TotalCount`، `PageNumber`، `PageSize` و `TotalPages` است.


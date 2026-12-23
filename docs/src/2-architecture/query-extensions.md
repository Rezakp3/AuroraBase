# الگوی Query Extensions

برای جلوگیری از تکرار شرط‌ها و فیلترهای رایج روی `IQueryable<T>` (مانند فیلتر کردن رکوردهای حذف‌شده، جستجوی متنی یا فیلتر بر اساس وضعیت)، از **Query Extensions** استفاده می‌کنیم.

## مزایای Query Extensions

- خوانایی بالای کوئری‌ها در Handlerها
- قابلیت ترکیب‌پذیری (Composability)
- استفاده مجدد در بخش‌های مختلف پروژه

## نمونه پیاده‌سازی

```csharp
public static class UserQueryExtensions
{
    public static IQueryable<User> WhereActive(this IQueryable<User> query)
        => query.Where(u => u.IsActive && !u.IsDeleted);

    public static IQueryable<User> SearchByName(this IQueryable<User> query, string? term)
    {
        if (string.IsNullOrWhiteSpace(term))
            return query;

        return query.Where(u => u.FullName.Contains(term));
    }
}
```


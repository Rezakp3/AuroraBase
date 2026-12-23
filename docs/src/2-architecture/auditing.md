# ردگیری تاریخ‌ها با Interceptor

در **AuroraBase**، ثبت خودکار زمان ایجاد (`CreatedAt`) و زمان آخرین ویرایش (`UpdatedAt`) به جای انجام دستی در Handlerها، توسط **EF Core SaveChangesInterceptor** در لایه `Infrastructure` انجام می‌شود.

## نحوه عملکرد

هنگام فراخوانی `SaveChangesAsync`، Interceptor تمام موجودیت‌هایی که از اینترفیس پایه (مانند `IAuditableEntity`) پیروی می‌کنند و وضعیت آن‌ها `Added` یا `Modified` است را شناسایی کرده و مقادیر زمانی را به صورت خودکار تنظیم می‌کند.

```csharp
public sealed class AuditableEntityInterceptor : SaveChangesInterceptor
{
    public override ValueTask<InterceptionResult<int>> SavingChangesAsync(
        DbContextEventData eventData,
        InterceptionResult<int> result,
        CancellationToken cancellationToken = default)
    {
        var context = eventData.Context;
        if (context is null) return base.SavingChangesAsync(eventData, result, cancellationToken);

        var now = DateTime.UtcNow;
        foreach (var entry in context.ChangeTracker.Entries<IAuditableEntity>())
        {
            if (entry.State == EntityState.Added)
                entry.Entity.CreatedAt = now;

            if (entry.State is EntityState.Added or EntityState.Modified)
                entry.Entity.UpdatedAt = now;
        }

        return base.SavingChangesAsync(eventData, result, cancellationToken);
    }
}
```


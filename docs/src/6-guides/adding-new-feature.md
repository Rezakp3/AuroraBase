# افزودن یک فیچر جدید (قدم به قدم)

برای افزودن یک قابلیت جدید (مثلاً مدیریت محصولات) در **AuroraBase**، مراحل زیر را دنبال کنید:

## ۱. تعریف Entity در `Core`
موجودیت جدید را در `Core/Entities/` ایجاد کرده و در صورت نیاز `IAuditableEntity` را پیاده‌سازی کنید.

## ۲. ثبت در `IApplicationDbContext` و `Infrastructure`
- `DbSet<Product>` را به `IApplicationDbContext` اضافه کنید.
- پیکربندی جدول را با `IEntityTypeConfiguration<Product>` در `Infrastructure` بنویسید و مایگریشن ایجاد کنید.

## ۳. پیاده‌سازی CQRS در `Application`
در پوشه `Application/Features/Products/`، کلاس‌های `Command`، `Query`، `Validator` و `Handler` را ایجاد کنید.

## ۴. ایجاد Endpoint در `Api`
یک کنترلر جدید با ارث‌بری از `BaseController` در `Api/Controllers/` بسازید و درخواست‌ها را به `Mediator.Send(...)` ارسال کنید.


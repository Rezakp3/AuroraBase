# پایپ‌لاین Middlewareها

ترتیب قرارگیری Middlewareها در `Program.cs` اهمیت حیاتی دارد. در **AuroraBase**، پایپ‌لاین به ترتیب زیر پیکربندی شده است:

1. **Global Exception Handler**: دریافت و مدیریت تمام خطاهای پیش‌بینی‌نشده.
2. **HTTPS Redirection & Security Headers**: تنظیم هدرهای امنیتی.
3. **Routing**: مسیریابی درخواست‌ها.
4. **CORS**: اعمال سیاست‌های دسترسی مبدا.
5. **Authentication & Token Blacklist**: احراز هویت JWT و بررسی بلک‌لیست توکن.
6. **Authorization**: بررسی دسترسی‌های RBAC.
7. **Endpoints**: اجرای اکشن کنترلر.


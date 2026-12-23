# Aurora.Logger و ردیابی لاگ

ماژول **`Aurora.Logger`** زیرساخت لاگینگ ساختاریافته (Structured Logging) را برای ثبت رویدادها، خطاها و ردیابی درخواست‌ها (Request Tracing) فراهم می‌کند.

## قابلیت‌های کلیدی

- ثبت خودکار `TraceId` و `UserId` در تمام لاگ‌های یک درخواست.
- تفکیک سطوح لاگ (`Information`، `Warning`، `Error`، `Critical`).
- قابلیت ارسال لاگ‌ها به خروجی‌های مختلف (Console، File، Seq یا Elasticsearch).


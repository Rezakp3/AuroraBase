# مدیریت سراسری خطاها

در **AuroraBase**، نیازی به نوشتن `try/catch` در کنترلرها یا Handlerها نیست. تمام استثناها (Exceptions) توسط **Global Exception Handling Middleware** (یا `IExceptionHandler`) دریافت شده و به پاسخ استاندارد `ApiResult` تبدیل می‌شوند.

## نگاشت خطاها به کد وضعیت HTTP

- `ValidationException` ← `400 Bad Request`
- `UnauthorizedAccessException` ← `401 Unauthorized`
- `ForbiddenAccessException` ← `403 Forbidden`
- `NotFoundException` ← `404 Not Found`
- سایر خطاهای پیش‌بینی‌نشده ← `500 Internal Server Error` (همراه با ثبت کامل در `Aurora.Logger`)


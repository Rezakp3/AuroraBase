# ساختار ApiResult و کدهای وضعیت

تمام Endpointهای **AuroraBase** خروجی خود را در قالب کلاس استاندارد `ApiResult` یا `ApiResult<T>` برمی‌گردانند تا کلاینت‌ها همیشه با یک ساختار JSON یکسان مواجه شوند.

## ساختار نمونه

```json
{
  "isSuccess": true,
  "statusCode": 200,
  "message": "عملیات با موفقیت انجام شد.",
  "data": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "userName": "ali.rezaei"
  },
  "errors": null
}
```

در صورت بروز خطای اعتبارسنجی یا منطقی، `isSuccess` برابر `false` بوده و جزئیات در فیلد `errors` قرار می‌گیرد.


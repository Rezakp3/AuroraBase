# دسترسی‌ها و RBAC

مدیریت دسترسی در **AuroraBase** بر اساس الگوی **RBAC (Role-Based Access Control)** و **Permission-Based Authorization** پیاده‌سازی شده است.

## تعریف دسترسی‌ها

هر کاربر می‌تواند دارای یک یا چند نقش (`Role`) باشد و هر نقش مجموعه‌ای از مجوزها (`Permission`) را در بر می‌گیرد.

## اعمال روی کنترلرها

```csharp
[Authorize(Policy = "Users.Read")]
[HttpGet]
public async Task<ActionResult<ApiResult<List<UserDto>>>> GetUsers()
{
    return Ok(await Mediator.Send(new GetUsersQuery()));
}
```


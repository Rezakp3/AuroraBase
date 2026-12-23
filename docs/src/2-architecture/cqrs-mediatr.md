# الگوی CQRS و MediatR

تمام عملیات خواندن (Queries) و نوشتن (Commands) در **AuroraBase** با استفاده از کتابخانه **MediatR** و در قالب الگوی **CQRS** پیاده‌سازی می‌شوند.

## ساختار استاندارد یک Feature

هر قابلیت در لایه `Application` در پوشه مخصوص به خود قرار می‌گیرد و شامل بخش‌های زیر است:

- **Command / Query**: تعریف ورودی و نوع خروجی (`IRequest<TResponse>`).
- **Validator**: اعتبارسنجی ورودی با `FluentValidation`.
- **Handler**: منطق اصلی اجرا (`IRequestHandler<TRequest, TResponse>`).

## نمونه Command

```csharp
public sealed record CreateItemCommand(string Title) : IRequest<ApiResult<Guid>>;

public sealed class CreateItemHandler(IApplicationDbContext context)
    : IRequestHandler<CreateItemCommand, ApiResult<Guid>>
{
    public async Task<ApiResult<Guid>> Handle(CreateItemCommand request, CancellationToken ct)
    {
        var entity = new Item { Title = request.Title };
        context.Items.Add(entity);
        await context.SaveChangesAsync(ct);

        return ApiResult<Guid>.Success(entity.Id);
    }
}
```


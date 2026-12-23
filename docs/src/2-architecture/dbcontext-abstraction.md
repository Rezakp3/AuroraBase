# انتزاع با IApplicationDbContext

در **AuroraBase**، لایه `Application` به هیچ عنوان به `Infrastructure` یا `EF Core` وابستگی مستقیم ندارد (یا از طریق اینترفیس `IApplicationDbContext` انتزاع شده است). این کار تست‌پذیری و نگهداری کد را به شدت افزایش می‌دهد.

## تعریف اینترفیس

```csharp
public interface IApplicationDbContext
{
    DbSet<User> Users { get; }
    // سایر DbSetها

    Task<int> SaveChangesAsync(CancellationToken cancellationToken = default);
}
```

## استفاده در Handler

```csharp
public sealed class GetUserByIdHandler(IApplicationDbContext context)
    : IRequestHandler<GetUserByIdQuery, UserDto?>
{
    public async Task<UserDto?> Handle(GetUserByIdQuery request, CancellationToken ct)
    {
        return await context.Users
            .AsNoTracking()
            .Where(x => x.Id == request.Id)
            .Select(x => new UserDto(x.Id, x.UserName))
            .FirstOrDefaultAsync(ct);
    }
}
```


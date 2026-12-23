# مدیریت متمرکز پکیج‌ها (CPM)

**AuroraBase** از قابلیت **Central Package Management (CPM)** در .NET استفاده می‌کند. تمام نسخه‌های پکیج‌های NuGet در فایل `Directory.Packages.props` در ریشه مخزن تعریف شده‌اند.

## مزایای CPM

- جلوگیری از تداخل نسخه‌ها (Version Mismatch) بین پروژه‌های مختلف (`Api`، `Application`، `Infrastructure` و `Aurora.*`).
- به‌روزرسانی آسان و یکپارچه پکیج‌ها از یک نقطه.

## نمونه ساختار `Directory.Packages.props`

```xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="MediatR" Version="12.4.1" />
    <PackageVersion Include="FluentValidation" Version="11.10.0" />
  </ItemGroup>
</Project>
```


### Adicionando referências entre os projetos

Se você esta usando ***Visual Studio Code***, deixe o terminal apontando para a pasta **Taste**, copie os comandos abaixo e cole no ***Terminal*** e o as referências serão acrescentadas automáticamente.

```PowerShell
cd .\01-FrontEnd\Taste.Web\
dotnet add reference ..\..\02-Business\Taste.Application\Taste.Application.csproj
dotnet add reference ..\..\02-Business\Taste.Domain\Taste.Domain.csproj
dotnet add reference ..\..\03-Infrastructure\Taste.DataAccess\Taste.DataAccess.csproj
cd  ..\..
cd .\02-Business\Taste.Application\
dotnet add reference ..\..\02-Business\Taste.Domain\Taste.Domain.csproj
dotnet add reference ..\..\03-Infrastructure\Taste.DataAccess\Taste.DataAccess.csproj
cd  ..\..
cd .\03-Infrastructure\Taste.DataAccess\
dotnet add reference ..\..\02-Business\Taste.Domain\Taste.Domain.csproj
cd  ..\..
cd
```
O resultado esperado é o seguinte:

> Taste.Web.csproj
```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>netcoreapp3.1</TargetFramework>
    <UserSecretsId>aspnet-Taste.Web-2E0A87B4-5E5E-45A8-98CC-9775D992EE1D</UserSecretsId>
  </PropertyGroup>


  <ItemGroup>
    <None Update="app.db" CopyToOutputDirectory="PreserveNewest" ExcludeFromSingleFile="true" />
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore" Version="3.1.2" />
    <PackageReference Include="Microsoft.AspNetCore.Identity.EntityFrameworkCore" Version="3.1.2" />
    <PackageReference Include="Microsoft.AspNetCore.Identity.UI" Version="3.1.2" />
    <PackageReference Include="Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation" Version="3.1.2" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="3.1.2" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="3.1.2" />
    <PackageReference Include="Stripe.net" Version="35.3.0" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\..\02-Business\Taste.Application\Taste.Application.csproj" />
    <ProjectReference Include="..\..\02-Business\Taste.Domain\Taste.Domain.csproj" />
    <ProjectReference Include="..\..\03-Infrastructure\Taste.DataAccess\Taste.DataAccess.csproj" />
  </ItemGroup>

</Project>
```

> Taste.Application.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <ItemGroup>
    <ProjectReference Include="..\Taste.Domain\Taste.Domain.csproj" />
    <ProjectReference Include="..\..\03-Infrastructure\Taste.DataAccess\Taste.DataAccess.csproj" />
  </ItemGroup>

  <PropertyGroup>
    <TargetFramework>netcoreapp3.1</TargetFramework>
  </PropertyGroup>

</Project>
```

> Taste.Domain.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netcoreapp3.1</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Identity.EntityFrameworkCore" Version="3.1.2" />
    <PackageReference Include="Microsoft.AspNetCore.MVC" Version="2.2.0" />
  </ItemGroup>

</Project>
```

> Taste.DataAccess.csproj

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netcoreapp3.1</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.Identity.EntityFrameworkCore" Version="3.1.2" />
    <PackageReference Include="Microsoft.AspNetCore.MVC" Version="2.2.0" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Design" Version="3.1.2">
      <IncludeAssets>runtime; build; native; contentfiles; analyzers; buildtransitive</IncludeAssets>
      <PrivateAssets>all</PrivateAssets>
    </PackageReference>
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="3.1.2" />
  </ItemGroup>

  <ItemGroup>
    <ProjectReference Include="..\..\02-Business\Taste.Domain\Taste.Domain.csproj" />
  </ItemGroup>

</Project>
```
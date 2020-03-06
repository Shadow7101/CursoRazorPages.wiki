### Adicionando referências as bibliotecas do projeto

Se você esta usando ***Visual Studio Code***, deixe o terminal apontando para a pasta **Taste**, copie os comandos abaixo e cole no ***Terminal*** e o as referências serão acrescentadas automáticamente.

```PowerShell
cd .\01-FrontEnd\Taste.Web\
dotnet remove package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation
dotnet add package Stripe.net
cd ..\..
cd .\02-Business\Taste.Domain\
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore
dotnet add package Microsoft.AspNetCore.MVC
cd ..\..
cd .\03-Infrastructure\Taste.DataAccess\
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.AspNetCore.MVC
dotnet add package Microsoft.EntityFrameworkCore.Design
cd ..\..
del .\01-FrontEnd\Taste.Web\data\Migrations\*.cs
rd .\01-FrontEnd\Taste.Web\data\Migrations\
del .\01-FrontEnd\Taste.Web\Data\ApplicationDbContext.cs
rd .\01-FrontEnd\Taste.Web\Data
del .\01-FrontEnd\Taste.Web\app.db
cd
```
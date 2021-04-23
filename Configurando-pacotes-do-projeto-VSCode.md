### Adicionando referências as bibliotecas do projeto

Se você esta usando ***Visual Studio Code***, deixe o terminal apontando para a pasta **Taste**, copie os comandos abaixo e cole no ***Terminal*** e o as referências serão acrescentadas automáticamente.

```PowerShell
cd .\01-FrontEnd\Taste.Web\
dotnet remove package Microsoft.EntityFrameworkCore.Sqlite
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 3.1.14
dotnet add package Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation --version 3.1.14
dotnet add package Stripe.net
cd ..\..
cd .\02-Business\Taste.Domain\
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 3.1.14
dotnet add package Microsoft.AspNetCore.MVC --version 2.2.0
cd ..\..
cd .\03-Infrastructure\Taste.DataAccess\
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore --version 3.1.14
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 3.1.14
dotnet add package Microsoft.AspNetCore.MVC --version 2.2.0
dotnet add package Microsoft.EntityFrameworkCore.Design --version 3.1.14
cd ..\..
del .\01-FrontEnd\Taste.Web\data\Migrations\*.cs
rd .\01-FrontEnd\Taste.Web\data\Migrations\
del .\01-FrontEnd\Taste.Web\Data\ApplicationDbContext.cs
rd .\01-FrontEnd\Taste.Web\Data
del .\01-FrontEnd\Taste.Web\app.db
cd
```

> O resultado esperado para o projeto **Taste.Web** é o seguinte:

![](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/17-Solution-a.png)

> O resultado esperado para o projeto **Taste.Application** é o seguinte:

![](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/17-Solution-b.png)

> O resultado esperado para o projeto de **Taste.Domain** é o seguinte:

![](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/17-Solution-c.png)

> O resultado esperad para o projeto de **Taste.DataAccess** é o seguinte:

![](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/17-Solution-d.png)
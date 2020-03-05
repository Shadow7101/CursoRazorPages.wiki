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
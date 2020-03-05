### Entity Framework Troubleshooting
> 04/03/2020

Comandos de migration do Visual Studio
```PowerShell
add-migration AddIdentityAndCategory
update-database
drop-database
remove-migration
```
Para os commando de Entity Framework funcionarem na linha de comando do dotnet pode ser que seja necessário o seguinte comando:
```PowerShell
dotnet tool install --global dotnet-ef
```

Comandos de migrations do Vistual Studio Code
```PowerShell
dotnet ef migrations add AddIdentityAndCategory 
dotnet ef database update
dotnet ef database drop
dotnet ef migrations remove
```

Caso tenha problemas no dotnet ef (Entity Framework Core) acrescente as seguintes bibliotecas a seu projeto:
```PowerShell
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Design
dotnet add package Microsoft.EntityFrameworkCore.Tools
dotnet add package Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore
```

Links uteis:
- [Learn Entity Framework Core](https://www.learnentityframeworkcore.com/)
- [Microsoft: Introdução ao Entity Framework 6 Code First usando o MVC 5](https://docs.microsoft.com/pt-br/aspnet/mvc/overview/getting-started/getting-started-with-ef-using-mvc/)
- [Stackoverflow: Entity Framework rollback and remove bad migration](https://stackoverflow.com/questions/22680446/entity-framework-rollback-and-remove-bad-migration)
- [Devmedia: Criando bases de dados com Migrations](https://www.devmedia.com.br/entity-framework-core-criando-bases-de-dados-com-migrations/36776)
- [Referência de ferramentas de Entity Framework Core-CLI .NET](https://docs.microsoft.com/pt-br/ef/core/miscellaneous/cli/dotnet)

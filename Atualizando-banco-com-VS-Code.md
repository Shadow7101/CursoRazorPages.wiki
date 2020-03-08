### Atualizando banco

Se você esta usando **Visual Studio Code**, deixe o terminal apontando para a pasta **03-Infrastructure\Taste.DataAccess**.

- Precisamos identificar se o Entity Framework funciona em seu ambiente, para isso digite o comando:
```PowerShell
cd .\03-Infrastructure\Taste.DataAccess\
dotnet ef
```
> O resultado esperado é o seguinte: 

![](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/dotnet-ef.PNG)

* Caso obtenha um resultado diferente, utilize o seguinte comando para corrigir seu ambiente: 
```PowerShell
dotnet tool install --global dotnet-ef
```

Criei um artigo [Entity Framework Troubleshooting](https://github.com/Shadow7101/CursoRazorPages/wiki/Entity-Framework-Troubleshooting), pode ajudar se alguem (eu) tiver problema no Entity Framework no futuro.

* Para criar o migration, utilize o seguinte comando:
```PowerShell
dotnet ef migrations add Passo1 --startup-project ..\..\01-FrontEnd\Taste.Web\Taste.Web.csproj
```
> Note que o nome do ``migration`` é **Passo1**.

* Para atualizar o banco de dados com as tabelas do Identity utilize o seguinte comando:
```PowerShell
dotnet ef database update --startup-project ..\..\01-FrontEnd\Taste.Web\Taste.Web.csproj
```
> O resultado esperado é o seguinte:

![](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/19-dotnet-ef.png)

> O banco de dado deverá ficar da seguinte forma:

![Banco de dados](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/database-update.PNG)
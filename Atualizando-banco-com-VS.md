### Atualizando banco com Visual Studio
> Se você esta usando ***Visual Studio***, recomendamos o uso do ***Package Manage Console***.

Caso algum dos comandos abaixo não funcione, criei um artigo [Entity Framework Troubleshooting](https://github.com/Shadow7101/CursoRazorPages/wiki/Entity-Framework-Troubleshooting), pode ajudar se alguem (eu) tiver problema no Entity Framework no futuro.


No ***Package Manage Console*** selecione o projeto **Taste.DataAccess** e execute os seguintes comandos: 
```powershell
add-migration Passo1
```
> Note que o nome do ``migration`` é **Passo1**.

* Para atualizar o banco de dados com as tabelas do Identity utilize o seguinte comando:
```PowerShell
update-database
```
* Veja abaixo como ficou o banco gerado:

![database](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/database-update.PNG)

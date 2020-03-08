### Adicionando referências aos módulos do projeto
> Se você esta usando ***Visual Studio***, recomendamos o uso do ***Package Manage Console***.

1. No ***Package Manage Console*** selecione o projeto **Taste.Web** e execute os seguintes comandos: 
```powershell
uninstall-package Microsoft.EntityFrameworkCore.Sqlite
install-package Microsoft.AspNetCore.Mvc.Razor.RuntimeCompilation
install-package Microsoft.EntityFrameworkCore.SqlServer
install-package Stripe.net
install-package Newtonsoft.Json
```
2. Exclua a pasta **Data** do projeto **Taste.Web**.
3. Exclua o arquivo **app.db** da pasta **Taste.Web**. 

***
4. No ***Package Manage Console*** selecione o projeto **Taste.Application** e execute o seguinte comando: 
```powershell
install-package Microsoft.AspNetCore.MVC
install-package Newtonsoft.Json
```
5. Ainda em **Taste.Domain** exclua o arquivo **Class1.cs** caso exista.
***
6. No ***Package Manage Console*** selecione o projeto **Taste.Domain** e execute o seguinte comando: 
```powershell
install-package Microsoft.AspNetCore.MVC
install-package Newtonsoft.Json
```
7. Ainda em **Taste.Domain** exclua o arquivo **Class1.cs** caso exista.
***
8. No ***Package Manage Console*** selecione o projeto **Taste.DataAccess** e execute o seguinte comando: 
```powershell
install-package Microsoft.AspNetCore.Identity.EntityFrameworkCore
install-package Microsoft.EntityFrameworkCore.SqlServer
install-package Microsoft.AspNetCore.MVC
install-package Newtonsoft.Json
```
9. Ainda em **Taste.DataAccess** exclua o arquivo **Class1.cs** caso exista.

# Criando uma Razor Page no Visual Studio

Siga o passo a passo para criar uma ```Razor Page```:

1. Para criar uma ```Razor Page``` no ***Visual Studio*** basta levar o mouse sobre a pasta que _conterá_ a ```RazorPage```, clique com o botão direito e no menu suspenso escolha ```Razor Page```:

![](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/22-Razor-Pages.png)

2. Na janela ```Add New Scaffolded Item``` escolha ```Razor Page``` e clique no ```Add```:

![](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/23-Razor-Pages.png)

3. Na janela ```Add Razor Page``` coloque um visto no item ```Generate PageModel class``` e selecione o layout conforme indicado abaixo, e clique em ```Add``` : 

![](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/24-Razor-Pages.png)

> Será gerada uma página, como abaixo: 

![](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/26-Razor-Pages.png)

> E uma classe ```CODE BEHIND``` como a abaixo: 

![](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/25-Razor-Pages.png)

4. Na classe ```Taste.Web\Pages\Settings\Category\index.cshtml.cs```, caso o ```namespace``` esteja errado, corrija o mesmo para:

```c#
namespace Taste.Web.Pages.Settings.Category
```
5. Na página ```Taste.Web\Pages\Settings\Category\index.cshtml```, caso o ```@model``` esteja errado, corrija o mesmo para:

```c#
@model Taste.Web.Pages.Settings.Category.IndexModel
```
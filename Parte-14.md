[[Voltar](https://github.com/Shadow7101/CursoRazorPages/wiki)]

## Criando a área de **Category** no projeto:

1. Dentro do projeto **Taste.Web**, dentro da pasta **Pages** crie uma nova pasta chamada **Settings**.
2. Dentro da pasta **Settings** crie uma nova pasta chamada **Category**.

3. Dentro da pasta **Category** crie uma nova ```Razor Page``` chamada **Index.cshtml**:

- Se estiver usando o **Visual Studio Code** veja [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Criando-uma-Razor-Page-no-VSCode)] como criar essa ```Razor Page```.

- Se estiver usando o **Visual Studio** veja [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Criando-uma-Razor-Page-no-Visual-Studio)] como criar essa ```Razor Page```.

4. Localize o arquivo **_Layout.cshtml**, e altere a linha que aponta para a página de privacidade:

> Antes da alteração, ela deve ser assim:

```html
<li class="nav-item">
    <a class="nav-link text-white" asp-area="" asp-page="/Privacy">Privacy</a>
</li>
``` 

> Depois da alteração deve ficar da seguinte forma:

```html
<li class="nav-item dropdown">
    <a href="" class="nav-link text-white dropdown-toggle" href="#" data-toggle="dropdown">
        Configurações
    </a>
    <div class="dropdown-menu">
        <a class="dropdown-item text-white" asp-page="/Settings/Category/Index">
            Categorias
        </a>
    </div>
</li>
``` 

> Veja [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Layout-V2)] como ficará o arquivo **_Layout.cshtml**.

5. Na página Taste.Web\Pages\Settings\Category\index.cshtml, substitua a palavra ***index*** por ***Categorias***, no título e no documento.

6. Execute o projeto e veja se esta tudo como esperado.

> Execute seu projeto, veja [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Execute-seu-projeto-no-VSCODE)] o procedimento para o **Visual Studio Code**.
> Para executar o projeto no **Visual Studio**, basta pressionar **F5**.

[[Voltar](https://github.com/Shadow7101/CursoRazorPages/wiki)]
[[Voltar](https://github.com/Shadow7101/CursoRazorPages/wiki)]

## Ajuste do CSS do front-end.

- Altere o arquivo **site.css**(01-FrontEnd\Taste.Web\wwwroot\css\site.css) para que fique como o neste [link](https://github.com/Shadow7101/CursoRazorPages/wiki/site.css).
- Acesse o site [Bootswatch](https://bootswatch.com) e escolha o tema **Flat and modern**, faça downlaod do arquivo `bootstrap.css` desse tema, salve na pasta **Taste.Web\wwwroot\css** e substitua o link para este arquivo na página ***Taste.Web\Pages\Shared\\_Layout.cshtml***.
- Ainda no mesmo arquivo, na tag ```<header>```, a primeira depois de ```<body>``` subistitua a classe **bg-white** por **bg-primary**.
- No link com a classe **navbar-brand** acrescente a classe **text-white**. 
- Nos links de *Home* e *Privacy* subistitua a classe **text-dark** por **text-white**.
- No ```<footer>``` subistitua a classe **text-muted** pelas classes **text-white bg-primary**.
- No arquivo **Taste.Web/Pages/Shared/_LoginPartial.cshtml** subistitua as classes dos links ```Login``` e ```Register``` de **text-white** para **text-dark**.

[[Aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/_Layoutout.cshtml-e-_LoginPartial.cshtml)] você encontra como o código de **_Layoutout.cshtml** e **_LoginPartial.cshtml** devem ter ficado.

- Execute o projeto e veja se esta tudo como esperado.

> Execute seu projeto, veja [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Execute-seu-projeto-no-VSCODE)] o procedimento para o **Visual Studio Code**.
> Para executar o projeto no **Visual Studio**, basta pressionar **F5**.


[[Voltar](https://github.com/Shadow7101/CursoRazorPages/wiki)]
### Criando Referência entre projetos no Visual Studio

- No Visual Studio, na Solution Explorer, no projeto Taste.Web, no item **Dependencias** (```Dependencies```), clique com o botão direito e escola **Adicionar Referência...** (```Add Reference...```) (*imagem 1*):

![imagem 1](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/add-reference.png)

- Caso de certo, jurgirá a janela **Gerenciador de Referências**, nesta janela, selecione todos os módulos e clique em **OK** (*imagem 2*): 

![Reference Manager](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/Reference%20Manager.png)

- Considere a seguinte tabela e adicone as referencias nos outros projetos, abaixo da tabela posto as imagens de como as referencias devem ficar:

| No projeto abaixo:| Taste.Web  | Taste.Application  | Taste.DataAccess | Taste.Domain |
|-------------------|------------|--------------------|------------------|--------------|
| Taste.Web         |            |         X          |        X         |      X       |
| Taste.Application |            |                    |        X         |      X       |
| Taste.DataAccess  |            |                    |                  |      X       |
| Taste.Domain      |            |                    |                  |              |

Taste.Web

![Referencias de Taste.Web](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/taste.web.project.references.png)

Taste.Application

![Referencias de Taste.Application](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/taste.application.project.references.png)

Taste.DataAccess

![Referencias do projeto Taste.DataAccess](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/taste.data-access.project.references.png)

Taste.Domain

![Referencias do projeto Taste.Domain](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/taste.domain.project.references.png)
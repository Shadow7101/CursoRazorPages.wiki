### Parte 15 

Criando a página Categoria Item.

1. No projeto **Taste.Web** dentro da pasta **Category** (Taste.Web\Pages\Settings\Category\), crie uma nova ```Razor Page``` chamada **Item**:

- Crie o arquivo **Item.cshtml.cs** com o seguinte conteudo:

```cs
using Microsoft.AspNetCore.Mvc.RazorPages;
namespace Taste.Web.Pages.Settings.Category
{
    public class ItemModel : PageModel
    {
        public void OnGet()
        {
        }
    }
}
```

- Crie o arquivo **Item.cshtml** com o seguinte conteudo:

```html
@page
@model Taste.Web.Pages.Settings.Category.ItemModel
@{
    ViewData["Title"] = "Categoria";
    Layout = "~/Pages/Shared/_Layout.cshtml";
}
<h1>Nova Categoria</h1>
```

2. Altere o arquivo **index.cshtml** com o seguinte conteudo:

```html
@page
@model Taste.Web.Pages.Settings.Category.IndexModel
@{
    ViewData["Title"] = "Categorias";
    Layout = "~/Pages/Shared/_Layout.cshtml";
}
<div class="border backgroundWhite container">
    <div class="row">
        <div class="col-6">
            <h2 class="text-primary">Categorias</h2>
        </div>
        <div class="col-6 text-right">
            <a asp-page="Item" class="btn btn-primary">
                <i class="fas fa-plus"></i>
                Nova categoria
            </a>
        </div>
    </div>
</div>
```

### Parte 15 

Criando o serviço que lista categorias.

1. Crie uma pasta no projeto chamada **Controllers**.

2. Dentro da pasta **Controllers** crie uma nova classe chamada **CategoryController.cs**.

3. Altere o conteudo do arquivo **CategoryController.cs** para o seguinte:

```c#
using Microsoft.AspNetCore.Mvc;
using Taste.Models.Interfaces;
using System;

namespace Taste.Web.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class CategoryController : Controller
    {
        private readonly IUnitOfWork unitOfWork;

        public CategoryController(IUnitOfWork _unitOfWork)
        {
            this.unitOfWork = _unitOfWork;
        }

        [HttpGet]
        public IActionResult Get()
        {
            try
            {
                var l = this.unitOfWork.Category.GetAll();
                return Json(new { data = l });
            }
            catch (Exception ex)
            {
                return BadRequest(ex.Message);
            }
        }
    }
}
```

4. Execute o projeto e veja se esta tudo como esperado.

> Execute seu projeto, veja [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Execute-seu-projeto-no-VSCODE)] o procedimento para o **Visual Studio Code**.

> Para executar o projeto no **Visual Studio**, basta pressionar **F5**.

> Caso o controller esteja funcionando corretamente o resultado ao clicar no endereço [[https://localhost:5001/api/Category](https://localhost:5001/api/Category)] será algo próximo ao modelo abaixo:

```json
{
  "data": {
    "result": [],
    "id": 152,
    "exception": null,
    "status": 5,
    "isCanceled": false,
    "isCompleted": true,
    "isCompletedSuccessfully": true,
    "creationOptions": 0,
    "asyncState": null,
    "isFaulted": false
  }
}
```

### Parte 15 

Criando a tabela que lista categorias.

1. Altere o arquivo **index.cshtml** com o seguinte conteudo:

```html
@page
@model Taste.Web.Pages.Settings.Category.IndexModel
@{
    ViewData["Title"] = "Index";
    Layout = "~/Pages/Shared/_Layout.cshtml";
}
<div class="border backgroundWhite container">
    <div class="row">
        <div class="col-6">
            <h2 class="text-primary">Categorias</h2>
        </div>
        <div class="col-6 text-right">
            <a asp-page="Item" class="btn btn-primary">
                <i class="fas fa-plus"></i>
                Nova categoria
            </a>
        </div>
    </div>
    <br /><br />
    <table id="DT_Load" class="table table-striped table-bordered" style="width: 100%;">
        <thead>
            <tr>
                <th>Nome da categoria</th>
                <th>Ordem de exibição</th>
                <th>&nbsp;</th>
            </tr>
        </thead>
    </table>
</div>
@section Scripts {
    <script src="~/js/Category.js"></script>
}
```

2. Dentro da pasta **wwwroot** existe uma pasta chamada **js**, crie o arquivo **Category.js** dentro desta pasta com o seguinte conteudo:

```js
var dataTable;

$(document).ready(function () {
    loadList();
});

function loadList() {
    dataTable = $('#DT_Load').DataTable({
        "ajax": {
            "url": "/api/Category",
            "type": "GET",
            "datatype": "json"
        },
        "columns": [
            { "data": "name", "width": "40%" },
            { "data": "order", "width": "30%" },
            {
                "data": "id",
                "render": function (data) {
                    return `<div class="text-center">
                                <a href="/Settings/Category/Item?id=${data} class="btn btn-success text-white" style="cursor: pointer; width: 100%;">
                                    <i class="far far-edit"></i>Editar
                                </a>
                                <a href="/Settings/Category/Item?id=${data} class="btn btn-success text-white" style="cursor: pointer; width: 100%;">
                                    <i class="far far-trash-alt"></i>Excluir
                                </a>
                            </div>`;
                }, "width": "30%"
            }
        ],
        "language": {
            "emptyTable": "Nenhum registro encontrado!"
        }
    });
}
```

3. Execute o projeto e veja se esta tudo como esperado.

> Execute seu projeto, veja [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Execute-seu-projeto-no-VSCODE)] o procedimento para o **Visual Studio Code**.

> Para executar o projeto no **Visual Studio**, basta pressionar **F5**.

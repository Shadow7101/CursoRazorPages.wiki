
# CursoRazorPages

### Parte 1

Criando projetos:

> O sistema esta seguindo a arquitetura **DDD** onde o sistema fica separado em camadas, considerando a camada de FrontEnd (***01-FrontEnd***), onde teremos o projeto Web, geralmente com o no da Solução, seguido de Web (exemplo ***Taste.Web***).

- A arquitetura final é a da imagem abaixo:

![](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/15-Solution.png)

- Caso esteja usando **Visual Studio** veja [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Criando-projeto-no-Visual-Studio)] o passo a passo para criar o projeto.

- Se você esta usando ***Visual Studio Code*** pegue [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Criando-projeto-no-Visual-Studio-Code)] os comandos de ***Terminal*** para criar seu projeto.

### Parte 2

Corrigindo a versão do framework dos projetos:

> Quando criamos projetos pela linha de comando (ou não) nem sempre o dotnet cria todos os projetos apontando para o mesmo framework, sendo assim se faz necessário abrir o **arquivo de projeto** de todos os projetos e checar para **qual framework** este arquivo esta apontando, minha preferencia é o último framework estavel, veja o modelo abaixo:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netcoreapp3.1</TargetFramework>
  </PropertyGroup>

</Project>
```

### Parte 3

Adicionando referências as bibliotecas nos projetos:

> Se considerarmos que você esta usando o Visual Studio, é necessário abrir o **Package Manage Console**, se você esta usando o Visual Studio Code, basta abrir o **TERMINAL**.

- Se você usando **Visual Studio Code** [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Configurando-pacotes-do-projeto-VSCode)] você encontra um script que executa as ações necessárias.
- Se você esta usando o **Visual Studio**, clique [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Configurando-pacotes-no-VisualStudio)] e siga o passo a passo com as ações necessárias.


### Parte 4

Criando o contexto de acesso a dados do projeto:

- Na raiz do projeto **Taste.DataAccess** crie uma nova classe chamada **ApplicationDbContext.cs** e deixe essa classe com a aparencia abaixo:

```c#
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;

namespace Taste.DataAccess
{
    public class ApplicationDbContext : IdentityDbContext
    {
        public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options): base(options)
        {

        }

    }
}

```

### Parte 5

Ajustando arquivo **startup.cs** a camada de frontend:

- Altere o `startup.cs` na área de **ConfigureServices** para que fique da seguinte forma:
```c#
public void ConfigureServices(IServiceCollection services)
{
    services.AddDbContext<ApplicationDbContext>(options =>options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection")));
    services.AddDefaultIdentity<IdentityUser>(options => options.SignIn.RequireConfirmedAccount = true).AddEntityFrameworkStores<ApplicationDbContext>();
    services.AddMvc(options => options.EnableEndpointRouting = false).SetCompatibilityVersion(Microsoft.AspNetCore.Mvc.CompatibilityVersion.Version_3_0);
    services.AddControllersWithViews().AddRazorRuntimeCompilation();
}
```
- Altere o `startup.cs` na área de **Configure** para que fique da seguinte forma:
```c#
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    if (env.IsDevelopment())
    {
        app.UseDeveloperExceptionPage();
        app.UseDatabaseErrorPage();
    }
    else
    {
        app.UseExceptionHandler("/Error");
        // The default HSTS value is 30 days. You may want to change this for production scenarios, see https://aka.ms/aspnetcore-hsts.
        app.UseHsts();
    }

    app.UseHttpsRedirection();
    app.UseStaticFiles();

    app.UseAuthentication();
    app.UseAuthorization();

    app.UseMvc();
}
```

### Parte 6

Referenciando os projetos:

> Em qualquer arquitetura evoluida uma aplicação é separada em camadas determinadas, na arquitetura DDD uma máxima é persistente, todas as camadas ***referenciam*** a camada de domínio e a camada de dominio não ***referencia*** ninguém.

 As referências devem ser criadas da seguinte forma:
 
| No projeto abaixo:| Taste.Web  | Taste.Application  | Taste.DataAccess | Taste.Domain |
|-------------------|------------|--------------------|------------------|--------------|
| Taste.Web         |            |         X          |        X         |      X       |
| Taste.Application |            |                    |        X         |      X       |
| Taste.DataAccess  |            |                    |                  |      X       |
| Taste.Domain      |            |                    |                  |              |

- Se você esta usando ***Visual Studio Code*** criei um script [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Criando-Refer%C3%AAncia-entre-projetos)] para acrescentar as referências nos projetos conforme a tabela.
- Se você esta usando ***Visual Studio*** veja [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Criando-Refer%C3%AAncia-entre-projetos-no-Visual-Studio)] o passo a passo de como criar as referências.
- Após adicionar as referências corrija a referencia no arquivo ***Startup.cs*** removendo ***Taste.Web.Data*** e adicionando a referência para ***Taste.DataAccess***.  
- Em seguida corrija a referência no arquivo ***\Taste.Web\Pages\\_ViewImports.cshtml*** removendo ***Taste.Web.Data*** e adicionando a referência para ***Taste.DataAccess***.  

### Parte 7

Ajuste do CSS do front-end.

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

### Parte 8

Acrescentando os seguintes plugins ao projeto.

Os seguintes plugins vão ser utilizados pelo projeto:
- [jqueryui.com](https://jqueryui.com/).
- [datatables.net](http://datatables.net/).
- [fontawesome.com](https://fontawesome.com/).
- [Toastr](https://codeseven.github.io/toastr/)([CDN](https://cdnjs.com/libraries/toastr.js/latest)).
- [Sweet Alert](https://sweetalert.js.org/guides/#installation). 
- [Tiny Docs](https://www.tiny.cloud/docs/demo/full-featured/) ([CDN](https://www.tiny.cloud/my-account/dashboard)).
- [jquery.timepicker](http://www.jonthornton.com/jquery-timepicker/).

Para acrescentar os plugins, acrescente os seguintes `links` CSS no topo do arquivo **_Layout.cshtml**
```html
<!--CSS:-->
<link rel="stylesheet" href="https://cdn.datatables.net/1.10.16/css/jquery.dataTables.min.css" />        
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/jqueryui/1.12.1/jquery-ui.min.css" />        
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/toastr.js/latest/css/toastr.min.css" />        
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/jquery-timepicker/1.10.0/jquery.timepicker.css" />
```

Acrescemte o seguintes `links` JS no rodapé do arquivo **_Layout.cshtml**
```html
<!--JS-->
<script src="https://kit.fontawesome.com/e19c476714.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/cleave.js/1.4.10/cleave.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/cleave.js/1.4.10/addons/cleave-phone.us.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jqueryui/1.12.1/jquery-ui.min.js"></script>
<script src="https://cdn.datatables.net/1.10.16/js/jquery.dataTables.min.js"></script>
<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/jquery.serializeJSON/2.9.0/jquery.serializejson.min.js"></script>
<script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/toastr.js/latest/js/toastr.min.js"></script>
<script src="https://unpkg.com/sweetalert/dist/sweetalert.min.js"></script>
<script src="https://cloud.tinymce.com/stable/tinymce.min.js?apiKey=g28lhnxtlihu4l4a381gw7tz47voznshwbi10lmsvlekrfme"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery-timepicker/1.10.0/jquery.timepicker.js"></script>  
```

### Parte 9

Atualizando banco de dados:

- No arquivo ```Taste.Web\appsettings.json``` altere a string de conexão para que fique da seguinte forma:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=(local);Database=Taste.Web-53bc9b9d;Trusted_Connection=True;MultipleActiveResultSets=true"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "AllowedHosts": "*"
}
```
- Se você esta usando **Visual Studio Code**, continue [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Atualizando-banco-com-VS-Code)].
- Se você esta usando **Visual Studio**, continue [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Atualizando-banco-com-VS)].

### Parte 10

Criando a classe/tabela **Category**:

1. No projeto **Taste.Domain** crie uma nova pasta chamada **Entities**.
2. Dentro desta nova pasta crie uma classe chamada **Category.cs**:
3. Ajuste o código da classe para que fique da seguinte forma:

```c#
using System;
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace Taste.Domain.Entities
{
    public class Category
    {
        [Key]
        [Column("CategoryId")]
        public short Id { get; set; }

        [Required(ErrorMessage = "Este campo é de preenchimento obrigatório!")]
        [StringLength(100)]
        [Display(Name = "Nome da categoria")]
        public string Name { get; set; }

        [Range(1, 32000, ErrorMessage = "O valor deste campo não é válido!")]
        [Display(Name = "Ordem de exibição")]
        public short Order { get; set; }
    }
}
```
4. Ajuste o código da classe **ApplicationDbContext.cs** do projeto **Taste.DataAccess** acescentando o **DbSet** para a classe **Category.cs**, o resultado esperado é o abaixo:

```c#
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore;
using Taste.Domain.Entities;

namespace Taste.DataAccess
{
    public class ApplicationDbContext : IdentityDbContext
    {
        public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options)
        {

        }

        public DbSet<Category> Categories { get; set; }
    }
}
```

5. Execute os comando para atualizar o **Migration**, adicionando o **Passo2** e atualizando banco de dados:
- Se você esta usando **Visual Studio**, pode ver o procedimento [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Atualizando-banco-com-VS)].
- Se você esta usando **Visual Studio Code**, pode ver o procedimento [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Atualizando-banco-com-VS-Code)].
- [[Aqui](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/20-dotnet-ef.PNG)] os commando corrigidos para o **Visual Studio Code**.
- [[Aqui](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/21-dotnet-ef.PNG)] o banco de dados atualizado.

### Parte 11

Padrão **"Repository"**, criando ***repositório genérico***:

1. No projeto **Taste.Models** crie uma pasta chamada **Interfaces**.
2. Na pasta **Interfaces** crie uma nova classe chamada **IRepository.cs**.
3. O código dessa classe deve ser o seguinte:

```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Linq.Expressions;
using System.Threading.Tasks;

namespace Taste.Models.Interfaces
{
    public interface IRepository<T> where T : class
    {
        Task<T> Get(int id);

        Task<IEnumerable<T>> GetAll(
            Expression<Func<T, bool>> filter = null,
            Func<IQueryable<T>, IOrderedEnumerable<T>> orderBy = null,
            string includeProperties = null
            );

        Task<T> GetFirstOrDefault(
            Expression<Func<T, bool>> filter = null,
            string includeProperties = null
            );

        Task Add(T entity);
        void Remove(T entity);
        Task Remover(int id);
    }
}
```
4. No projeto **Taste.DataAccess** crie uma nova pasta chamada **Repository*.
5. Nessa nova pasta **Repository** crie uma nova classe chamada **RepositoryBase**.
6. Essa nova classe deve ter o seguinte código:

```c#
using Microsoft.EntityFrameworkCore;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Linq.Expressions;
using System.Threading.Tasks;
using Taste.Models.Interfaces;

namespace Taste.DataAccess.Repository
{
    public class BaseRepository<T> : IRepository<T> where T : class
    {
        protected readonly DbContext Context;

        internal DbSet<T> dbSet;

        public BaseRepository(DbContext context)
        {
            Context = context;
            this.dbSet = context.Set<T>();
        }

        public async Task Add(T entity)
        {
            await this.dbSet.AddAsync(entity);
        }

        public async Task<T> Get(int id)
        {
            return await this.dbSet.FindAsync(id);
        }
        public void Remove(T entity)
        {
            dbSet.Remove(entity);
        }

        public async Task Remover(int id)
        {
            T entityToRemove = await dbSet.FindAsync(id);
            Remove(entityToRemove);
        }

        public async Task<IEnumerable<T>> GetAll(Expression<Func<T, bool>> filter = null, Func<IQueryable<T>, IOrderedEnumerable<T>> orderBy = null, string includeProperties = null)
        {
            IQueryable<T> query = dbSet;
            if (filter != null)
                query = query.Where(filter);

            if (!string.IsNullOrEmpty(includeProperties))
            {
                foreach (var includeProperty in includeProperties.Split(new char[] { ',' }, StringSplitOptions.RemoveEmptyEntries))
                {
                    query = query.Include(includeProperty);
                }
            }

            if (orderBy != null)
            {
                var q = orderBy(query);
                return q.ToList();
            }

            return await query.ToListAsync();
        }

        public async Task<T> GetFirstOrDefault(Expression<Func<T, bool>> filter = null, string includeProperties = null)
        {
            IQueryable<T> query = dbSet;
            if (filter != null)
                query = query.Where(filter);

            if (!string.IsNullOrEmpty(includeProperties))
            {
                foreach (var includeProperty in includeProperties.Split(new char[] { ',' }, StringSplitOptions.RemoveEmptyEntries))
                {
                    query = query.Include(includeProperty);
                }
            }

            return await query.FirstOrDefaultAsync();
        }

    }
}
```

### Parte 12

Padrão **"Repository"**, criando ***repositório especializado*** para a classe **Category**:

1. Crie uma nova classe dentro do projeto **Taste.Models** na pasta **Interfaces** chamada **ICategoryRepository.cs**.
2. O código de **ICategoryRepository.cs** deve ser o seguinte:

```c#
using Microsoft.AspNetCore.Mvc.Rendering;
using System.Collections.Generic;
using System.Threading.Tasks;
using Taste.Domain.Entities;

namespace Taste.Models.Interfaces
{
    public interface ICategoryRepository : IRepository<Category>
    {
        Task<IEnumerable<SelectListItem>> GetCategoryListForDropDown();

        Task Update(Category entity);
    }
}
```
3. Agora, dentro do projeto **Taste.DataAccess** dentro da pasta **Repository** crie a classe **CategoryRepository.cs**.
4. Abaixo, o código da classe **CategoryRepository.cs**:
```c#
using Microsoft.AspNetCore.Mvc.Rendering;
using Microsoft.EntityFrameworkCore;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Taste.Domain.Entities;
using Taste.Models.Interfaces;

namespace Taste.DataAccess.Repository
{
    public class CategoryRepository : BaseRepository<Category>, ICategoryRepository
    {
        private readonly ApplicationDbContext _db;

        public CategoryRepository(ApplicationDbContext db) : base(db)
        {
            _db = db;
        }

        public async Task<IEnumerable<SelectListItem>> GetCategoryListForDropDown()
        {
            return await _db.Categories.Select(i => new SelectListItem()
            {
                Text = i.Name,
                Value = i.Id.ToString()
            }).ToListAsync();
        }

        public async Task Update(Category entity)
        {
            var model = await _db.Categories.FirstOrDefaultAsync(x => x.Id == entity.Id);

            model.Name = entity.Name;
            model.Order = entity.Order;

            await _db.SaveChangesAsync();
        }
    }
}
```
### Parte 13

Padrão **"UnitOfWork"**:

1. Crie uma nova classe dentro do projeto **Taste.Models** na pasta **Interfaces** chamada **IUnitOfWork.cs**.
2. O código dessa classe deve ser o seguinte:

```c#
using System;
using System.Threading.Tasks;

namespace Taste.Models.Interfaces
{
    public interface IUnitOfWork : IDisposable
    {
        ICategoryRepository Category { get; }
        Task Save();
    }
}
```
3. Agora, dentro do projeto **Taste.DataAccess** dentro da pasta **Repository** crie a classe **UnitOfWork.cs**.
4. Abaixo, o código da classe **UnitOfWork.cs**:
```c#
using System;
using System.Collections.Generic;
using System.Text;
using System.Threading.Tasks;
using Taste.Models.Interfaces;

namespace Taste.DataAccess.Repository
{
    public class UnitOfWork : IUnitOfWork
    {
        private readonly ApplicationDbContext context;

        public UnitOfWork(ApplicationDbContext _context)
        {
            context = _context;
            Category = new CategoryRepository(context);
        }

        public ICategoryRepository Category { get; private set; }

        public async Task Save()
        {
            await context.SaveChangesAsync();
        }

        public void Dispose()
        {
            context.Dispose();
        }
    }
}
```
5. Altere a classe **Startup.cs** do projeto **Taste.Web** acrescentando as seguintes referências:

```c#
using Taste.Models.Interfaces;
using Taste.DataAccess.Repository;
```

6. Então altere a área **ConfigureServices** para que fique da seguinte forma:
```c#
public void ConfigureServices(IServiceCollection services)
{
    services.AddDbContext<ApplicationDbContext>(options => options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection")));
    services.AddDefaultIdentity<IdentityUser>(options => options.SignIn.RequireConfirmedAccount = true).AddEntityFrameworkStores<ApplicationDbContext>();

    services.AddScoped<IUnitOfWork, UnitOfWork>();

    services.AddMvc(options => options.EnableEndpointRouting = false).SetCompatibilityVersion(Microsoft.AspNetCore.Mvc.CompatibilityVersion.Version_3_0);
    services.AddControllersWithViews().AddRazorRuntimeCompilation();
}
```

### Parte 14 

Criando a área de **Category** no projeto:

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

5. Na página Taste.Web\Pages\Settings\Category\index.cshtml, substitua a palavra ***index*** por ***Categorias***, no título e no documento.

6. Execute o projeto e veja se esta tudo como esperado.

> Execute seu projeto, veja [[aqui](https://github.com/Shadow7101/CursoRazorPages/wiki/Execute-seu-projeto-no-VSCODE)] o procedimento para o **Visual Studio Code**.
> Para executar o projeto no **Visual Studio**, basta pressionar **F5**.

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

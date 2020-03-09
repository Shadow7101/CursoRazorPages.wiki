[[Voltar](https://github.com/Shadow7101/CursoRazorPages/wiki)]

## Corrigindo o framework dos projetos.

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
[[Voltar](https://github.com/Shadow7101/CursoRazorPages/wiki)]
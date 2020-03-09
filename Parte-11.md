[[Voltar](https://github.com/Shadow7101/CursoRazorPages/wiki)]

## Padrão **"Repository"**, criando ***repositório genérico***.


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

[[Voltar](https://github.com/Shadow7101/CursoRazorPages/wiki)]
[[Voltar](https://github.com/Shadow7101/CursoRazorPages/wiki)]

## Criando o contexto de acesso a dados do projeto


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

[[Voltar](https://github.com/Shadow7101/CursoRazorPages/wiki)]
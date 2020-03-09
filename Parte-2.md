> [[Voltar](https://github.com/Shadow7101/CursoRazorPages/wiki)]

# Parte 2

## Corrigindo o framework dos projetos

> Quando criamos projetos pela linha de comando (ou não) nem sempre o dotnet cria todos os projetos apontando para o mesmo framework, sendo assim se faz necessário abrir o **arquivo de projeto** de todos os projetos e checar para **qual framework** este arquivo esta apontando, minha preferencia é o último framework estável, veja o modelo abaixo:

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>netcoreapp3.1</TargetFramework>
  </PropertyGroup>

</Project>
```


![](https://github.com/Shadow7101/CursoRazorPages/blob/master/01-FrontEnd/Taste.Web/wwwroot/Images/documentos/15-Solution.png)

> [[Voltar](https://github.com/Shadow7101/CursoRazorPages/wiki)]
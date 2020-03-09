[[Voltar](https://github.com/Shadow7101/CursoRazorPages/wiki)]

## Atualizando banco de dados:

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


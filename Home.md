## Общая информация
**Bloggers CMS** (старое название "People Discovery System") - это система управления контентом, разрабатываемая специально под задачи блогеров. Платформа разрабатывается как часть экосистемы вокруг проекта ["АйТиБорода"](https://itbeard.com).

## Тестовое окружение
Тестовое окружение обновляется при каждом новом коммите в ветку `develop`  
Также, выкатку кода на тестовое окружение можно запустить вручную на странице [`Actions`](https://github.com/itbeard/bloggers-cms/actions/workflows/deployment-test-action.yml)
- Интерфейс (проект Pds.Web): https://pds-web-dev.azurewebsites.net
- API (проект Pds.Api): https://pds-api-dev.azurewebsites.net 
- Swagger UI: https://pds-api-dev.azurewebsites.net/swagger

## Общение
Всё общение с контрибьюторами проекту ведется на discord-сервере "[Родная Айтишка](https://discord.gg/it)", канал "#bloggers-cms"

## Технологичесикй стек проекта
- [.NET 5](https://dotnet.microsoft.com/download/dotnet/5.0)
- [Entity Framework 5](https://docs.microsoft.com/en-us/ef/core/what-is-new/ef-core-5.0/whatsnew)
- [Autofac](https://autofac.org/)
- [Auth0](https://auth0.com/)
   - [How to use Auth0 in .NET Core projects](https://auth0.com/blog/securing-blazor-webassembly-apps/#Calling-the-Protected-API)
- [Swashbuckle](https://github.com/domaindrivendev/Swashbuckle.AspNetCore) (Swagger)
- SQL Server


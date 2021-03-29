## General info
**People Discovery System (PDS)** - a platform that allows the store and use of specific information about people like BIO, location, social links, etc. The platform is creating as a part of the ecosystem of "АйТиБорода" youtube-show and help store information about the new guests of the show.

## Links

### Development environment
Deploy to dev env triggered after PR or push to `develop` brunch
Also can be triggered manually from `Actions` page
- UI (Pds.Web): https://pds-web-dev.azurewebsites.net
- API (Pds.Api): https://pds-api-dev.azurewebsites.net 

### Production environment
Deploy to prod env triggered after PR or push to `main` brunch
- UI (Pds.Web): https://pds-web.azurewebsites.net
- API (Pds.Api): https://pds-api.azurewebsites.net 

### Чат для общения по проекту
Всё общение с контрибьюторами ведется на discord-сервере "[Родная Айтишка](https://discord.gg/it)", канал "#bloggers-cms"

## Technology stack
- [.NET 5](https://dotnet.microsoft.com/download/dotnet/5.0)
- [Entity Framework 5](https://docs.microsoft.com/en-us/ef/core/what-is-new/ef-core-5.0/whatsnew)
- [Autofac](https://autofac.org/)
- [Auth0](https://auth0.com/)
   - [How to use Auth0 in .NET Core projects](https://auth0.com/blog/securing-blazor-webassembly-apps/#Calling-the-Protected-API)
- [Swashbuckle](https://github.com/domaindrivendev/Swashbuckle.AspNetCore) (Swagger)
- SQL Server


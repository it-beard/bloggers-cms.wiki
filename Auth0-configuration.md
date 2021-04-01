Авторизация в системе работает через сервис Auth0.   
Авторизация на локальном окружении (на ваших машинках, localhost:5001, localhost:5003) работает для любого гугловского емейла

1. Register on Auth0
2. Create `Application` for UI and `API` for backend, populate `appsettings.json` in Pds.Web & Pds.Api
3. Delete default `Database` connection in Auth0
4. Add `Rule` with emails whitelist on Auth0 side

Useful page with instructions: https://auth0.com/blog/securing-blazor-webassembly-apps/
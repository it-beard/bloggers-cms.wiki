## Общая информация
Авторизация в системе работает через сервис Auth0.  

## Настройка собственного приложения для авторизации
Будет дополнено, описание ниже устарело
1. Register on Auth0
2. Create `Application` for UI and `API` for backend, populate `appsettings.json` in Pds.Web & Pds.Api
3. Delete default `Database` connection in Auth0
4. Add `Rule` with emails whitelist on Auth0 side

## Полезные ссылки
Инструкция по настроке Auth0 в Blazor: https://auth0.com/blog/securing-blazor-webassembly-apps/
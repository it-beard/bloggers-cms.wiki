## Общая информация
Авторизация в системе работает через сервис Auth0.  

## Авторизация на локальном окружении 
Авторизация на локальном окружении (на ваших машинках, localhost:5001, localhost:5003) работает для любого гугловского емейла

## Авторизация на тестовом окружении
На тестовом окружении работает Whitelist, т.е. только строго заданные емейлы могут авторизироваться на https://pds-web-dev.azurewebsites.net/clients   
Для включения вашего емейла в вайтлист напишите в дискорде Лексу (@itbeard)

## Настройка собственного приложения для авторизации
Будет дополнено, описание ниже не совсем актуально
1. Register on Auth0
2. Create `Application` for UI and `API` for backend, populate `appsettings.json` in Pds.Web & Pds.Api
3. Delete default `Database` connection in Auth0
4. Add `Rule` with emails whitelist on Auth0 side

## Полезные ссылки
Инструкция по настроке Auth0 в Blazor: https://auth0.com/blog/securing-blazor-webassembly-apps/
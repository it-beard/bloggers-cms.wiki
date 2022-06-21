## Общая информация
Авторизация в системе работает через сервис Auth0.  

## Настройка собственного приложения для авторизации
Будет дополнено, описание ниже устарело
1. Зарегистрируйтесь в Auth0
2. Создайте `Application` типа `Single Page Application`
* Запишите `Domain` и `Client ID` на странице `Settings`
* В поле `Allowed Callback URLs` внесите `https://{домен_вашего_фронтенда}/authentication/login-callback`.
The first value tells Auth0 which URL to call back after users authenticate.
* В поле `Allowed Logout URLs` внесите `https://{домен_вашего_фронтенда}`.
The second value tells Auth0 which URL users should be redirected to after they logout.
* Обновите содержимое файла `bloggers-cms/Pds/Pds.Web/wwwroot/appsettings.Production.json`:
   * `Auth0:Authority` = `Domain` из Aut0
   * `Auth0:ClientId` = `https://` + `Client ID` из Aut0 (пример `https://test-app.auth0.com`)
3. В Auth0 создайте `API` (поле `Identifier` придумате по своему вкусу и запомните, оно пригодится дальше)
* Обновите содержимое файла `bloggers-cms/Pds/Pds.Api/appsettings.json `:
   * `Auth0:Authority` = `Domain` из Auth0
   * `Auth0:ApiIdentifier` = `Identifier` из созданного API в Auth0
   * `Auth0:AllowedAppId` = тоже самое, что и `Auth0:ClientId` из файла `bloggers-cms/Pds/Pds.Web/wwwroot/appsettings.Production.json`(смотри выше)

4. В Auth0 удалите базу данных на вкладке `Authentication - Database` или уберите связь вашего `Application` с этой базой, что бы оставить возможность логине только через Google. Управлять способами логина можно на вкладке `Connections` вашего апликейшена в Auth0

5. В Auth0 в настройках `Tenant` установите значение `Default Audience` равное `Identifier` созданного выше API

6. Добавьте `Rule` в котором явно пропишите, какие емейлы имеют доступ к авторизации
* Пройдите в меню `Auth Pipeline - Rules`
   * Добавьте правило (rule) по шаблону `Whitelist` и внесите в него емейлы, которым разрешен доступ к авторизации.
   * Либо создайте правило со следующим кодом (если шаблона `Whitelist` вдруг нет в Auth0):
```
function userWhitelist(user, context, callback) {

  // Access should only be granted to verified users.
  if (!user.email || !user.email_verified) {
    return callback(new UnauthorizedError('Access denied.'));
  }

  const whitelist = [ 'user1@example.com', 'user2@example.com' ]; //authorized users
  const userHasAccess = whitelist.some(
    function (email) {
      return email === user.email;
    });

  if (!userHasAccess) {
    return callback(new UnauthorizedError('Access denied.'));
  }

  callback(null, user, context);
}
```
## Полезные ссылки
Инструкция по настроке Auth0 в Blazor: https://auth0.com/blog/securing-blazor-webassembly-apps/
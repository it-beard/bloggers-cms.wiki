# Подготовка БД
0. Установите [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) или любую другую SQL-native базу данных (Azure SQL Edge под ARM и т.п.)
1. Создайте базу с именем `pds` (или любым другим на ваш вкус)
2. Обновите строку подключения к БД `DefaultConnection` в файле `Pds\Pds.Api\appsettings.json`
3. Запустите миграцию базы данных. Для этого откройте консоль в корневой папке проекта и запустите команду "Update database" из файла `Pds\Pds.Data\ef-commands.cmd`
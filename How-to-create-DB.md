# Подготовка БД
0. Установите [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) и [SQL Server Management Studio (SSMS)](https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver15)
1. Через SSMS cоздайте базу с именем `pds` (или любым другим на ваш вкус)
2. Обновите строку подключения к БД `DefaultConnection` в файле `Pds\Pds.Api\appsettings.json`
3. Запустите миграцию базы данных. Для этого откройте cmd в корневой папке проекта и запустите команду "Update database" из файла `Pds\Pds.Data\ef-commands.cmd`
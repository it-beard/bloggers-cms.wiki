# Подготовка БД
0. Установите [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) или любую другую SQL-native базу данных (Azure SQL Edge под ARM и т.п.)
1. Создайте базу с именем `pds` (или любым другим на ваш вкус)
2. Обновите строку подключения к БД `DefaultConnection` в файле `Pds\Pds.Api\appsettings.json`

Миграция базы и инициализация данными произайдет автоматически при первом запуске бэкенда (Pds.Api). 
Если же вы хотите вручную запустить миграцию базы, то откройте консоль в корневой папке проекта и запустите команду "Update database" из файла `Pds\Pds.Data\ef-commands.cmd`
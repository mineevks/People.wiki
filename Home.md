Welcome to the People wiki!

База данных россиян.
Технологии:
.Net Core 5.0, MS SQL Server.

Запросы осуществляются с помощью HTTP методом POST. Все json запросы должны быть в кодировке UTF-8. Сервер возвращает ответ с HTTP статус 200 Ok.

# Методы:

* [AddCitizen](https://github.com/mineevks/People/wiki/AddCitizen)
* [UpdateCitizen](https://github.com/mineevks/People/wiki/UpdateCitizen)
* [DeleteCitizen](https://github.com/mineevks/People/wiki/DeleteCitizen)
* [GetCitizens](https://github.com/mineevks/People/wiki/GetCitizens)
* [ImportCsv](https://github.com/mineevks/People/wiki/ImportCsv)
* [ExportCsv](https://github.com/mineevks/People/wiki/ExportCsv)
* [GenerateCitizens](https://github.com/mineevks/People/wiki/GenerateCitizens)

# Старт:
Для тестовых целей приложение может быть запущено локально.

Подключение к MS SQL настроить в файле People.Api/appsettings.json

Пример, сборка:
dotnet publish -c Release

Пример, запуск:
dotnet People.Api.dll 

После запуска, приложение доступно по ip/порту:
http://localhost:5000

Swagger доступен по ссылке:
http://localhost:5000/swagger/index.html
(при запуске приложения из виртуальной папки путь к "/swagger/v1/swagger.json" надо настроить в Startup.cs)

Для демонстрации работы методов Api, доступна коллекция Postman запросов:
https://www.getpostman.com/collections/4ea51164e2e9b61139d6
(после импорта заменить base url api на свой)



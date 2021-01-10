Метод позволяет найти граждан в бд и экспортировать их в csv файл.
В запросе указываются критерии поиска.

### Request url:
/api/Citizens/ExportCsv

### Request body:
```
{
  "searchRequest": {
    "guid": "83cc9bb6-c469-40b7-cf7b-08d8b4a03f6b",
    "name": "Name",
    "surname": "Surname",
    "patronymic": "Patronymic",
    "snils": "737 309 544 15",
    "inn": "771305227033",
    "dateOfBirthStart": "2020-01-06",
    "dateOfBirthEnd": "2022-01-06",
    "dateOfDeathStart": "2020-01-06",
    "dateOfDeathEnd": "2022-01-06"
  }
}
```

### Description:
| Field      | Description |Required |
| ----------- | ----------- | ----------- |
| guid | Внутренний идентификатор гражданина | no |
| name | Имя, 30 символов | no |
| surname | Фамилия, 30 символов | no |
| patronymic | Отчество, 30 символов | no |
| snils | СНИЛС | no |
| inn | ИНН | no |
| dateOfBirthStart| Дата рождения от | no |
| dateOfBirthEnd| Дата рождения до | no |
| dateOfDeathStart | Дата смерти от| no |
| dateOfDeathEnd | Дата смерти до| no |


### Response body Raw - Success:
Файл в формате csv
```
Name,Surname,Patronymic,Snils,Inn,DateOfBirth,DateOfDeath
Name2,Surname2,Patronymic2,8029175863,771305227033,1910-01-06,2001-01-01
```


### Response body Raw - Error. Example:
Файл в формате csv
```

```



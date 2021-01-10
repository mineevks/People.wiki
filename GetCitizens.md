Метод позволяет найти граждан в бд.
В запросе указываются критерии поиска.

### Request url:
/api/Citizens/GetCitizens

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


### Response body - Success:
```
{
    "citizens": [
        {
            "guid": "83cc9bb6-c469-40b7-cf7b-08d8b4a03f6b",
            "name": "Name",
            "surname": "Surname",
            "patronymic": "Patronymic",
            "snils": 73730954415,
            "inn": 771305227033,
            "dateOfBirth": "2021-01-05",
            "dateOfDeath": "2021-01-05"
        }
    ]
}
```


### Response body - Error. Example:
```
{
    "error": {
        "code": "BadRequest",
        "desc": "ModelState.Keys: $.searchRequest"
    }
}
```

### Description:
| Field      | Description |Required |
| ----------- | ----------- | ----------- |
| code  | Тип ошибки. (В данным случае BadRequest) | yes |
| desc  | Описание ошибки (В данным случае проблема с критериями поиска searchRequest) | yes |


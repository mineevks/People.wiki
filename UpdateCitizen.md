Метод позволяет редактировать гражданина в бд.

### Request url:
/api/Citizens/UpdateCitizen

### Request body:
```
{
  "citizen": {
    "guid": "57156f6d-0904-4da4-03c8-08d8b4a0b816",
    "name": "Name",
    "surname": "Surname",
    "patronymic": "Patronymic",
    "snils": "737 309 544 15",
    "inn": "771305227033",
    "dateOfBirth": "2021-01-06",
    "dateOfDeath": "2021-01-06"
  }
}
```

### Description:
| Field      | Description |Required |
| ----------- | ----------- | ----------- |
| guid | Внутренний идентификатор гражданина | yes |
| name | Имя, 30 символов | yes |
| surname | Фамилия, 30 символов | yes |
| patronymic | Отчество, 30 символов | yes |
| snils | СНИЛС | no |
| inn | ИНН | no |
| dateOfBirth | Дата рождения | yes |
| dateOfDeath | Дата смерти | no |


### Response body - Success:
```
{
}
```


### Response body - Error. Example:
```
{
    "error": {
        "code": "BadRequest",
        "desc": "ModelState.Keys: $.citizen.dateOfBirth"
    }
}
```

### Description:
| Field      | Description |Required |
| ----------- | ----------- | ----------- |
| code  | Тип ошибки. (В данным случае BadRequest) | yes |
| desc  | Описание ошибки (В данным случае проблема с полем dateOfBirth) | yes |


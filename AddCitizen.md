Метод позволяет добавлять нового гражданина в бд.

### Request url:
/api/Citizens/AddCitizen

### Request body:
```
{
  "citizen": {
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
    "guid": "39b022ca-6c43-414a-57d7-08d8b48f6a2f"
}
```

### Description:
| Field      | Description |Required |
| ----------- | ----------- | ----------- |
| guid  | Внутренний идентификатор гражданина, может быть затем использован в методах редактирование/удаления пользователя | yes |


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


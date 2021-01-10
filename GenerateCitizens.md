Метод позволяет сгенерировать тестовые записи с гражданами в бд.
(Добавление тестовых полей: snils, inn не реализовано)

### Request url:
/api/Citizens/GenerateCitizens

### Request body:
```
{
   "numberOfCitizens":10000
}
```

### Description:
| Field      | Description |Required |
| ----------- | ----------- | ----------- |
| numberOfCitizens | Количество тестовых записей с гражданами | yes |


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
        "desc": "ModelState.Keys: $.numberOfCitizens"
    }
}
```

### Description:
| Field      | Description |Required |
| ----------- | ----------- | ----------- |
| code  | Тип ошибки. (В данным случае BadRequest) | yes |
| desc  | Описание ошибки. (В данным случае проблема с полем numberOfCitizens) | yes |


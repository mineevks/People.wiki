Метод позволяет редактировать гражданина в бд.

### Request url:
/api/Citizens/DeleteCitizen

### Request body:
```
{
  "guid": "893454F6-9098-4398-AD5E-001598D553B4"
}
```

### Description:
| Field      | Description |Required |
| ----------- | ----------- | ----------- |
| guid | Внутренний идентификатор гражданина | yes |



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
        "desc": "Citizen's guid not found"
    }
}
```

### Description:
| Field      | Description |Required |
| ----------- | ----------- | ----------- |
| code  | Тип ошибки. (В данным случае BadRequest) | yes |
| desc  | Описание ошибки (В данным случае проблема с полем guid - запись не была найдена) | yes |


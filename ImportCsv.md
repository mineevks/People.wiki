Метод позволяет импортировать граждан в бд из csv файла.

### Request url:
/api/Citizens/ImportCsv

### Request body form-data:
```

| KEY      | VALUE | DESCRIPTION |
| ----------- | ----------- | ----------- |
| file  | csv-import.csv | Файл в формате csv|

```


### Response body - Success:
```
{
    "recordsAdded": 2
}
```

### Description:
| Field      | Description |Required |
| ----------- | ----------- | ----------- |
| recordsAdded  | Количество добавленных записей | yes |


### Response body - Error. Example:
```
{
    "error": {
        "code": "BadRequest",
        "desc": "Exception: Name not valid: "
    }
}
```

### Description:
| Field      | Description |Required |
| ----------- | ----------- | ----------- |
| code  | Тип ошибки. (В данным случае BadRequest) | yes |
| desc  | Описание ошибки (В данным случае проблема с полем Name) | yes |


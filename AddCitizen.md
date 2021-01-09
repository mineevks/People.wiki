# AddCitizen

Добавлять нового гражданина

Request url:
/api/Citizens/AddCitizen

Request body:
`{`
  `"citizen": {`
    `"name": "string",`
    `"surname": "string",`
    `"patronymic": "string",`
    `"snils": "737 309 544 15",`
    `"inn": "771305227033",`
    `"dateOfBirth": "2021-01-06",`
    `"dateOfDeath": "2021-01-06"`
  `}`
`}`

Description:
| Field      | Description |
| ----------- | ----------- |
| name      | Имя       |
| surname | Фамилия        |


Response body:
`{`
    `"guid": "39b022ca-6c43-414a-57d7-08d8b48f6a2f"`
`}`

Description:
guid  - идентификатор гражданина внутри бд.

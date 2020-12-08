| path                | method  |
|---------------------|---------|
| /api/question/:questionId| PUT|

request
-----
| Header Parameter  | Description                              |
|---------|----------------------------------------------------|
| Authorization | token with token head name Bearer |

| path parameters | required/optional | data type | description |
|--|--|--|--|
| questionId| required | int | id of question |

| query parameters | required/optional | data type | description |
|--|--|--|--|
| none | N/A | N/A | N/A |

| Request body parameters | required/optional | data type | description |
|--|--|--|--|
id|required|int|id of question|
title| required |string | title of question |
type_id| required |int| type_id of question ( at v.0 : it is the constant value 1) |
type| optional |string| type of question |
choices| optional | array | list of choices |

* example

```
{
id:3,
title:"title",
type_id:1,
choices:[{"id":2,"question_id":2,"option_name":"b"},{"id":3,"question_id":2,"option_name":"c"},{"id":4,"question_id":2,"option_name":"d"}]
}
```

response
--------
| response code | type | message |
|---------------|---------|-----|
| 200           | json | Success |
| 422           | json | InvalidRequest |
| 500           | json | UnknownError |

| Response body parameters | data type | description |
|--|--|--|
| code| int | server response status code|
| result | array | list of question data |
| result.id | int | id of question |
| result.title| string | title of question |
| result.type_id| int| type_id of question |
| result.type| string| type of question |
| result.choices| array | list of choices |

* example

```javascript
{"code":200,"result":{"id":2,"survey_id":3,"title":"test","type_id":1,"type":"single choice","choices":[{"id":2,"question_id":2,"option_name":"b"},{"id":3,"question_id":2,"option_name":"c"},{"id":4,"question_id":2,"option_name":"d"}]}}

```
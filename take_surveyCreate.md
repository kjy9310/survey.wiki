| path                | method  |
|---------------------|---------|
| /api/take_survey| POST |

request
-----
| Header Parameter  | Description                              |
|---------|----------------------------------------------------|
| none| N/A|

| path parameters | required/optional | data type | description |
|--|--|--|--|
| none | N/A | N/A | N/A |

| query parameters | required/optional | data type | description |
|--|--|--|--|
| none | N/A | N/A | N/A |

| Request body parameters | required/optional | data type | description |
|--|--|--|--|
|name|required|string| name of the participant|
|email|required|string| email of the participant|
|survey_id|required|int| id of the survey|
|answers|required|object|  |
|answers.question_id|required|int| question id of survey|
|answers.choice_id|required|int| choice id of survey|

* example

```
{
    "name": "test",
    "email": "test@test.com",
    "survey_id": 3,
    "answers": [{
        "question_id": 2,
        "choice_id": 4
    }, {
        "question_id": 3,
        "choice_id": 14
    }, {
        "question_id": 5,
        "choice_id": 15
    }, {
        "question_id": 6,
        "choice_id": 16
    }]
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
| result | string| list of survey data |

* example

```javascript
{"code":200,"result":"Success "}

```
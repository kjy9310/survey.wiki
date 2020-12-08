| path                | method  |
|---------------------|---------|
| /api/question| GET |

request
-----
| Header Parameter  | Description                              |
|---------|----------------------------------------------------|
| Authorization | token with token head name Bearer |

| path parameters | required/optional | data type | description |
|--|--|--|--|
| none | N/A | N/A | N/A |

| query parameters | required/optional | data type | description |
|--|--|--|--|
| survey_id| required | int | id of survey |

| Request body parameters | required/optional | data type | description |
|--|--|--|--|

* example

```
/api/question?survey_id=3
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
| result.report[*n*].id | int | id of question |
| result.report[*n*].title| string | title of question |
| result.report[*n*].type_id| int| type_id of question |
| result.report[*n*].type| string| type of question |
| result.report[*n*].choices| array | list of choices |

* example

```javascript
{"code":200,"result":[{"id":2,"survey_id":3,"title":"test","type_id":1,"type":"single choice","choices":[{"id":2,"question_id":2,"option_name":"b"},{"id":3,"question_id":2,"option_name":"c"},{"id":4,"question_id":2,"option_name":"d"},{"id":5,"question_id":2,"option_name":"e"},{"id":8,"question_id":2,"option_name":"a"},{"id":12,"question_id":2,"option_name":""},{"id":13,"question_id":2,"option_name":""}]},{"id":3,"survey_id":3,"title":"test2","type_id":1,"type":"single choice","choices":[{"id":6,"question_id":3,"option_name":"0"},{"id":7,"question_id":3,"option_name":"1"},{"id":14,"question_id":3,"option_name":"2"}]},{"id":5,"survey_id":3,"title":"test3","type_id":1,"type":"single choice","choices":[{"id":15,"question_id":5,"option_name":""}]},{"id":6,"survey_id":3,"title":"test4","type_id":1,"type":"single choice","choices":[{"id":16,"question_id":6,"option_name":"5"}]}]}

```
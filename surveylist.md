| path                | method  |
|---------------------|---------|
| /api/survey| GET|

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
| none | N/A | N/A | N/A |

| Request body parameters | required/optional | data type | description |
|--|--|--|--|

* example

```
/survey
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
| result | array | list of survey data |
| result.report[*n*].id | int | id of survey |
| result.report[*n*].title| string | title of survey |
| result.report[*n*].description| string | description of survey |
| result.report[*n*].publisher_id| int| publisher_id of survey |

* example

```javascript
{"code":200,"result":[{"id":4,"title":"test1","description":"tst2","publisher_id":2},{"id":5,"title":"refreshTest","description":"test","publisher_id":2},{"id":6,"title":"new test2","description":"this is description","publisher_id":2},{"id":7,"title":"new test2","description":"this is description","publisher_id":2},{"id":3,"title":"new test2","description":"test","publisher_id":2},{"id":8,"title":"test","description":"test2desy","publisher_id":2}]}
```
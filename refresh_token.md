| path                | method  |
|---------------------|---------|
| /api/refresh_token| GET|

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
| expire | datetime | expiration time of the token |
| token | string | jwt token |
| result.report[*n*].id | int | primary key of makers table |
| result.report[*n*].name | string | name data of makers table |

* example

```javascript
{
"code":200,
"expire":"2020-12-08T19:40:52Z",
"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJJZCI6MiwiZXhwIjoxNjA3NDU2NDUyLCJvcmlnX2lhdCI6MTYwNzQ1Mjg1Mn0.ZKrsskPhZqQCzFtJ7fLVdEscCCTTwYQiKTKyo2HJCd4"
}
```
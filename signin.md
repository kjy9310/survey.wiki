| path                | method  |
|---------------------|---------|
| /api/signin| POST     |

request
-----

| path parameters | required/optional | data type | description |
|--|--|--|--|
| none | N/A | N/A | N/A |

| query parameters | required/optional | data type | description |
|--|--|--|--|
| none | N/A | N/A | N/A |

| Request body parameters | required/optional | data type | description |
|--|--|--|--|
| username  | required | string | username of user |
| password | required | string | password of user |

* example

```
{
  username:"testuser",
  password:"testuserpassword"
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
| expire | datetime | expiration time of the token |
| token | string | jwt token |

* example


```javascript
{
"code":200,
"expire":"2020-12-08T19:40:52Z",
"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJJZCI6MiwiZXhwIjoxNjA3NDU2NDUyLCJvcmlnX2lhdCI6MTYwNzQ1Mjg1Mn0.ZKrsskPhZqQCzFtJ7fLVdEscCCTTwYQiKTKyo2HJCd4"
}
```

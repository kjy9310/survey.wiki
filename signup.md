| path                | method  |
|---------------------|---------|
| /api/signup| POST     |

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


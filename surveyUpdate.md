| path                | method  |
|---------------------|---------|
| /api/survey/:surveyId| PUT |

request
-----
| Header Parameter  | Description                              |
|---------|----------------------------------------------------|
| Authorization | token with token head name Bearer |

| path parameters | required/optional | data type | description |
|--|--|--|--|
| surveyId| required | int | id of survey |

| query parameters | required/optional | data type | description |
|--|--|--|--|
| none | N/A | N/A | N/A |

| Request body parameters | required/optional | data type | description |
|--|--|--|--|
|id|required|int|id of the survey|
|title|required|string|title of the survey|
|description|required|string|descriptionof the survey|
|publisher_id|optional|int| publisher id of the survey = user id |
* example

```
{
id:3,
title:"title",
description:"description",
publisher_id:3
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
| result | object | list of survey data |
| result.id | int | id of survey |
| result.title| string | title of survey |
| result.description| string | description of survey |
| result.publisher_id| int| publisher_id of survey |

* example

```javascript
{"code":200,"result":{"id":4,"title":"test1","description":"tst2","publisher_id":2}}

```
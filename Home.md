# LIST of API

Auth
-----

Using JWT token 

| Header Parameter  | Description                              |
|---------|----------------------------------------------------|
| Authorization | token with TokenHeadName Bearer |

* example
~~~~
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJJZCI6MiwiZXhwIjoxNjA3NDU2NDUyLCJvcmlnX2lhdCI6MTYwNzQ1Mjg1Mn0.ZKrsskPhZqQCzFtJ7fLVdEscCCTTwYQiKTKyo2HJCd4
~~~~

| Method  |End Point|Description                                        |
|---------|------|----------------------------------------------------|
| POST|[signup](./signup)     | create publisher account |
| POST|[signin](./signin)     | check publisher information and return token |
| GET|[refresh_token](./refresh_token)     | refresh expired token |


scope
-----
* survey
* question
* take_survey

### Survey

endpoint : /survey

| Method  | Description                                        |
|---------|----------------------------------------------------|
| [GET](./survey/list)     | list of the survey a publisher has |
| [GET(/:survey_id)](./survey/detail)     | detailed information of a survey|
| [POST](./survey/create)    | create a survey|
| [DELETE(/:survey_id)](./survey/delete)  | deleted a survey |
| [PUT(/:survey_id)](./survey/update) | update a survey|

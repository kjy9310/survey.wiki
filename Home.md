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
| [GET](./survey/list)     | list of the surveys a publisher has |
| [GET(/:survey_id)](./survey/detail)     | detailed information of a survey|
| [POST](./survey/create)    | create a survey|
| [DELETE(/:survey_id)](./survey/delete)  | delete a survey |
| [PUT(/:survey_id)](./survey/update) | update a survey|

### Question

endpoint : /question

| Method  | Description                                        |
|---------|----------------------------------------------------|
| [GET](./question/list)     | list of the questions in a survey |
| [POST](./question/create)    | create a question|
| [DELETE(/:question_id)](./question/delete)  | delete a question|
| [PUT(/:question_id)](./question/update) | update a question|

### Take_Survey

endpoint : /take_survey

| Method  | Description                                        |
|---------|----------------------------------------------------|
| [GET(/:survey_id)](./take_survey/detail)     | a survey with questions |
| [POST](./take_survey/create)    | create a survey result|

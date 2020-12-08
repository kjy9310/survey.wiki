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
| [GET](./surveylist)     | list of the surveys a publisher has |
| [GET(/:survey_id)](./surveydetail)     | detailed information of a survey|
| [POST](./survey/create)    | create a survey|
| [DELETE(/:survey_id)](./surveydelete)  | delete a survey |
| [PUT(/:survey_id)](./surveyupdate) | update a survey|

### Question

endpoint : /question

| Method  | Description                                        |
|---------|----------------------------------------------------|
| [GET](./questionList)     | list of the questions in a survey |
| [POST](./questionCreate)    | create a question|
| [DELETE(/:question_id)](./questionDelete)  | delete a question|
| [PUT(/:question_id)](./questionUpdate) | update a question|

### Take_Survey

endpoint : /take_survey

| Method  | Description                                        |
|---------|----------------------------------------------------|
| [GET(/:survey_id)](./take_surveyDetail)     | a survey with questions |
| [POST](./take_surveyCreate)    | create a survey result|

#### Get user profile per App

**Scope:** This functionality is used for getting the basic personal data of the gamer.

**REST - API:** <http://server_IP_address/api/v1/app/userprofile>

**POST body parameters**
```
{
"app_name":"Game1",
"get_custom_attributes":boolean
}
```

**Headers**
```
"Authorization":"String"
"Content-Type": "application/json"
```
**Parameter Explanation**
  
**app_name**: Is the unique name of the personalized app or game.  
**get_custom_attributes**: By default is false. If is set to true the response contains also the custom_attributes JSON.


Exposed Call 
https://github.com/ubitech/entropy/blob/master/rest-api/src/main/java/eu/entropy/rest/repository/AppProfileRestController.java

**Response**: 
```
{
  "code": "SUCCESS",
  "returnobject": {
    "playerCharacter": "tasoszaf",
    "submittedTasks": 30,
    "lastScoreUpdate": "2017-05-04T09:58:52.017Z",
    "totalScore": 40,
    "ranking": 2,
    "badges": {
            "nameValuePairs": {
                "Temperature": 0.1,
                "Refresher": 0.5
            }
        },
    "validatedTasks": 0,
    "custom_attributes": {
      "map": {
        "attr2": "value2",
        "attr1": "value1"
      }
    },
    "answeredQuestions": 0,
    "hasActivitiesAt": [
      "fuentealamo"
    ]
  },
  "message": "Application profile data provided"
}
```
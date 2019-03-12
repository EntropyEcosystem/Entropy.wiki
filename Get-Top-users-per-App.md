#### Get TOP 10 of users per personalized app or serious game

**Scope:** This functionality is used for getting the top ten end-users that have the higher score in a specific personalized app or game.

**REST - API:** <http://server_IP_address/api/v1/app/gettopresults

**POST body parameters**
```
{
   "app_name": "string",
   "topResults": integer,
   "building_name": "string",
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
**topResults**: The number of results required by the app. The default value is 10.    
**building_name**:Is the unique name of the building (Is Optional--In order to get the Top10 user of all the buildings this parameter can be ommited)   
**get_custom_attributes**: By default is false. If is set to true the response contains also the custom_attributes JSON. 

Exposed Call 
https://github.com/ubitech/entropy/blob/master/rest-api/src/main/java/eu/entropy/rest/repository/AppProfileRestController.java

**Response**: 

```
{
  "code": "SUCCESS",
  "returnobject": [
    {
      "playerCharacter": "Mario",
      "lastBuildingSpace": "chemistry",
      "app_name": "Game1",
      "lastScoreUpdate": "Mar 28, 2017 1:27:41 PM",
      "totalScore": 120,
      "ranking": 1,
      "username": "entropy",
      "custom_attributes": {
        "map": {
          "attr2": "value2",
          "attr1": "value1"
        }
      }
    },
    {
      "playerCharacter": "elenielenieleni",
      "lastBuildingSpace": "chemistry",
      "app_name": "Game1",
      "lastScoreUpdate": "Mar 28, 2017 1:28:37 PM",
      "totalScore": 10,
      "ranking": 2,
      "username": "elenielenieleni",
      "custom_attributes": {
        "map": {
          "attr2": "value2",
          "attr1": "value1"
        }
      }
    }
  ],
  "message": "Application profile Top Results are as follows"
}
```

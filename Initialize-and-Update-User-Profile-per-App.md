#### Initialize User Profile per Application

**Scope:** This functionality is used for initializing & updating a user profile per application. if the app_name does not exist then is initialized, otherwise is updated.

**REST - API:** <http://server_IP_address/api/v1/app/update>

**POST body parameters**
```
{
"app_name":"myGameName",
"playerCharacter":"string",
"lastscore":"integer",
"lastRanking":"integer",
"buildingSpace":"string",
"custom_attributes":{"attr1":"value1","attr2":"value2"}
}
```
**Headers**
```
"Authorization":"String"
"Content-Type": "application/json"
```
**Parameter Explanation**
  
**app_name**: Is the unique name of the personalized app or game.    
**lastscore**: Achieved score after recommendation achievement.  
**lastRanking**: Achieved ranking on last score update  
**playerCharacter**: The avatar name of the played character.    
**buildingSpace**: The Last building space the player is in.    
**custom_attributes**: Custom attributes in JSONObject format, freely used by the client applications  

Exposed Call 
https://github.com/ubitech/entropy/blob/master/rest-api/src/main/java/eu/entropy/rest/repository/AppProfileRestController.java

**Response**: 
```
{
  "code": "SUCCESS",
  "message": "Application profile is succesfully updated",
  "returnobject": {
    "present": false
  }
}
```
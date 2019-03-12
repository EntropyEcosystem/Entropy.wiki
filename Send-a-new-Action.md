#### Send A new Action

**Scope:** This functionality is used by the personalized apps and games in order to inform ENTROPY platform that has been realized a new action that should be taken into account by the recommendation engine as a new context change (ex. an user changes an location or does an action upon a specific building object)

**REST - API:** <http://server_IP_address/api/v1/recommendation/action>

**POST body parameters**
```
{
	"app_name": "string",
	"description": "string",
	"custom_attributes": "JSONObject",
	"building_name": "string",
	"validatable": "boolean",
	"score": "int",
	"badge": "string",
	"action_type": "string",
	"action_validation": {
		"sensorDataStream": "string",
		"operation": "string",
		"targetValue": "double",
		"duration": "int"
	}
}
```
**Headers**
```
"Authorization":"String"
"Content-Type": "application/json"
```

**Parameter Explanation**
  
**id**: Is the unique id of the recommendation    
**description**:Description of the Action   
**building_name**:Building name where the action took place  
**custom_attributes**: Customized Info per App     
**validatable**: boolean depending on either the action is validatable  
**score**: points to gain for this action   
**badge**: badge to gain for this action   
**action_type**: Is optional and has to be one of the following { Comfort_Level_Temperature, Comfort_Level_CO2, Problem ,Click , Action , Location_Presence}  


In case the Action is validatable == true then the Action should be accompanied with the relevant information   
**sensorDataStream**: Sensor data stream URI to observe  
**operation && targetValue**: what value to expect from the sensorDataStream  
**duration**: duration in minutes until this action waits to be validated   

  
Exposed Call 
https://github.com/ubitech/entropy/blob/master/rest-api/src/main/java/eu/entropy/rest/repository/RecommendationRestController.java

**Response**: 

```
{
  "code": "SUCCESS",
  "message": "Action is succesfully stored at ENTROPY DB",
  "returnobject": {
    "present": false
  }
}
```
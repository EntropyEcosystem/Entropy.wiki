#### Method 11: Return Positive or Negative Feedback from a Recommendation

**Scope:** This functionality is used for getting back the positive or negative response of a user to a recommendation.

**REST - API:** <http://server_IP_address/api/v1/recommendation/feedback>

**POST body parameters**
```
{
	"id": "string",
	"app_name": "Game1",
	"feedback": "string",
        "points":integer
	"status": "string",
	"custom_attributes": "JSONObject"
}
```
**Headers**
```
"Authorization":"String"
"Content-Type": "application/json"
```

**Parameter Explanation**
  
**id**: Is the unique id of the recommendation.    
**feedback**: can be "POSITIVE" or "NEGATIVE"     
**points**: points to add to user application profile. may be same as defined at the recommendation template or different.  
**app_name**: the application name that consumed the published recommendations    
**status**:Is any new state the App wants to denote      
**custom_attributes**: Customized Info per App in JSONObject format.For example  
```
      "custom_attributes": {
		"index": 2,
		"type":"radioButton",
		"question": "Why is it unwise to block your radiators by placing furniture very close to them?"
	}
``` 
  
Exposed Call 
https://github.com/ubitech/entropy/blob/master/rest-api/src/main/java/eu/entropy/rest/repository/RecommendationRestController.java

**Response**: 

```
{
  "code": "SUCCESS",
  "message": "Recommendation is positively updated",
  "returnobject": {
    "present": false
  }
}
```
A more detailed metadata information about the end user feedback is send back via tha pub/sub broker . Please see:https://github.com/ubitech/entropy/wiki/Connection-to-ENTROPY-broker-to-get-Recommendations-feedback 
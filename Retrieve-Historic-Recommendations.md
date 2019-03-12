#### Get All Recommendations per end user

**Scope:** This functionality is used on behalf of the entropy - client in order to retrieve all recommendations per end user.

**REST - API:** <http://server_IP_address/api/v1/recommendation/collection>

**POST body parameters**
```
{
   "username":"string",
   "recommendationType":"string",
   "status":"string",
   "app_name":"string"
}
```

**Headers**
```
"Authorization":"String"
"Content-Type": "application/json"
```

**Parameter Explanation**

**username**: refers to the username.  
**app_name**: refers to the app_name the call is done.   
**recommendationType**: Is optional and has to be one of the following:
* Tip 
* Quizz  
* Question  
* Task  

**status**: Is optional and it's initial value is SEND. Next status updates depend on personal apps and games  
**Authentication** : Refers to a Authentication-token that is send on behalf of the entropy platform and gives authenticated access to specific resources depending on the person role. 

Exposed Call 
https://github.com/ubitech/entropy/blob/master/rest-api/src/main/java/eu/entropy/rest/repository/RecommendationRestController.java

**Response**: 

```
{
	"code": "SUCCESS",
	"returnobject": [{
			"feedback": "POSITIVE",
			"validated": true,
			"awarded": true,
			"description": "It's a very sunny day today. Switch off any unneeded lights to become the best in your team ",
                        "points": 10,
                        "badge": "Electrifying",
                        "badgerate": 0.1,
                        "recommendationTemplateName": "UMU Tip 01",
                        "completion_message": "Thanks for your time!",
			"action": {
				"validated": false,
				"awarded": false,
				"type": "Task",
				"custom_attributes": {
					"map": {}
				}
			},
			"id": "58f9db3574e49c20ffe34fac",
			"inDateTime": "2017-04-21T10:13:09.239Z",
			"recommendationType": "Task",
			"triggeringAttributes": [
				"temperature",
				"active_power"
			],
			"targetUser": "tasoszaf",
			"status": "TOBECHECKED"
		},
		{
			"feedback": "NONE",
			"validated": false,
			"awarded": false,
			"description": "It's a very sunny day today. Switch off any unneeded lights to become the best in your team ",
			"id": "58f9dc9d74e49c20ffe34fc1",
			"inDateTime": "2017-04-21T10:19:09.345Z",
			"recommendationType": "Task",
			"triggeringAttributes": [
				"temperature",
				"active_power"
			],
			"targetUser": "tasoszaf",
			"status": "SEND",
                        "activeFor": 60
		}
	],
	"message": "Return recommendations per user"
}
```

**NOTE** : For real time consumption of recommendations entropy-client should consume new recommendations from pub-sub framework. Broker URL can be found at the file https://github.com/ubitech/entropy/blob/master/app/src/main/resources/application.properties . The name of the topic is eu.entropy.personalized.recommendation and the topic selector context is context = 'username'

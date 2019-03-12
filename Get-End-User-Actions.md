#### Get End User Actions

**Scope:** This functionality is used by the personalized apps and games in order to analyze and manipulate further the submitted actions metadata (related or not to a specific action) in a period of time.

**REST - API:** <http://server_IP_address/api/v1/recommendation/custom_attributes>

**POST body parameters**
```
{
	"appName": "string",
	"dateFrom" : "string",
        "dateTo" : "string"
}
```
**Headers**
```
"Authorization":"String"
"Content-Type": "application/json"
```

**Parameter Explanation**
  
dateFrom: date from in "dd/MM/yyyy" format 
dateTo: date to in "dd/MM/yyyy" format
app_name:  application name

  
Exposed Call 
https://github.com/ubitech/entropy/blob/master/rest-api/src/main/java/eu/entropy/rest/repository/RecommendationRestController.java

**Response**: 

```
{
    "code": "SUCCESS",
    "returnobject": [
        {
            "validatable": false,
            "appName": "PersonalApp",
            "type": "Question",
            "username": "tzafeir",
            "points": 0,
            "feedback":"POSITIVE",
            "asociatedWith":"5a33d3abe7d4382c259f06cc",
            "status":"updated",
            "custom_attributes": {
                "nameValuePairs": {
                    "question": "Is it OK to have the windows open when the heating or cooling (air conditioner) is on22?",
                    "index": 0,
                    "correctIndex": 0,
                    "type": "radioButton",
                    "value": "Yes. It doesn't make a big difference."
                }
            }
        },
        {
            "building_name": "iig_v2",
            "validatable": false,
            "appName": "PersonalApp",
            "description": "Dashboard",
            "type": "Click",
            "username": "tzafeir",
            "points": 0,
            "custom_attributes": {
                "nameValuePairs": {
                    "date": "2017-12-15T15:57:29.049+0200",
                    "Other": "",
                    "token": "tzafeir"
                }
            }
        }
],
    "message": "Return end user actions per app for specific period of time"
}
```
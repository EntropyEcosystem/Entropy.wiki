#### Get latest measurement from main streams of an area/building

**Scope:** This functionality is used for getting the latest measurement of indoor temperature, outdoor temperature, energy consumption and energy production (all optional) from the main streams of an area/building

**REST - API:** <http://server_IP_address/api/v1/building/mainstreams/{building_name}>

**Headers**
```
"Authorization":"String"
"Content-Type": "application/json"
```

**Parameter Explanation**
  
**building_name**: The name of the area/building

Exposed Call 
https://github.com/ubitech/entropy/blob/master/rest-api/src/main/java/eu/entropy/rest/repository/BuildingSpaceRestController.java

**Response**: 

```
{
   "code":"SUCCESS",
   "returnobject":{
      "indoorTemperature":{
         "value":21.11111111111111,
         "timestamp":"Jun 20, 2017 2:00:00 PM"
      },
      "outdoorTemperature":{
         "value":25.11111111111111,
         "timestamp":"Jun 20, 2017 2:00:00 PM"
      },
      "energyConsumption":{
         "value":380671957,
         "timestamp":"Jun 20, 2017 2:00:00 PM"
      },
      "energyProduction":{
         "value":671957,
         "timestamp":"Jun 20, 2017 2:00:00 PM"
      }
   },
   "message":"Building Space main streams latest measurements"
}
```
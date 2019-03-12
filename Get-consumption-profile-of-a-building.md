#### Get consumption profile data of a building

**Scope:** This functionality is used for getting the consumption profile of a building in order to present some of the data at the ENTROPY personalized apps and Games.

**REST - API:** <http://server_IP_address/api/v1/building/consumption/{building_name}>

**Headers**
```
"Authorization":"String"
"Content-Type": "application/json"
```

**Parameter Explanation**
  
**building_name**: The name of the building

Exposed Call 
https://github.com/ubitech/entropy/blob/master/rest-api/src/main/java/eu/entropy/rest/repository/BuildingSpaceRestController.java

**Response**: 

```
{
	"code": "SUCCESS",
	"returnobject": {
		"energyConsuptionPerSqMeter": 1,
		"acceptingRecommendationsRatio": 50,
		"energyConsumptionPerOccupant": 10,
		"surface": 44,
		"numOfSensors": 20,
		"monthEnergyConsumption": 100,
		"engagedUsers": 2,
		"buildingSpace": "fuentealamo",
		"energyConsumptionComparisonWeekly": 5
	},
	"message": "Return Building energetic profile"
}
```
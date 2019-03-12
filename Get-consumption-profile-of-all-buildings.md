#### Method 13: Get consumption profile data of all the registered buildings

**Scope:** This functionality is used for getting the consumption profile of all the registered buildings of the ENTROPY-platform

**REST - API:** <http://server_IP_address/api/v1/building/total/consumption>


**Headers**
```
"Authorization":"String"
"Content-Type": "application/json"
```

**Response**: 

```
{
    "code": "SUCCESS",
    "returnobject": [
        {
            "energyConsuptionPerSqMeter": 428684.64,
            "energyConsumptionPerOccupant": 380671957,
            "surface": 888,
            "numOfSensors": 30,
            "currentEnergyConsumption": 380671957,
            "engagedUsers": 1,
            "buildingSpace": "chemistry",
            "energyConsumptionComparisonWeekly": 0
        },
        {
            "energyConsuptionPerSqMeter": 0,
            "energyConsumptionPerOccupant": 0,
            "surface": 44,
            "numOfSensors": 0,
            "currentEnergyConsumption": 0,
            "engagedUsers": 1,
            "buildingSpace": "fuentealamo",
            "energyConsumptionComparisonWeekly": 0
        }
    ],
    "message": "Return Building energetic profile"
}
```
where energyConsumptionComparisonWeekly is the current consumption minus the consumption one week ago at the same hour
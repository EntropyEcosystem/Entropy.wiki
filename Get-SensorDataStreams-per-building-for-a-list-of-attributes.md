#### Get SensorDataStreams per building for a list of attributes

**Scope:** This functionality is used for retrieving all sensor data streams that are located into a specific building space and monitor a list of attributes.

**REST - API:** <http://server_IP_address/api/v1/sensor/bulding/{building_name}/getstreams>

**POST body parameters**
```
["attribute1", "attribute"]
```
**Headers**
```
"Authorization":"String"
Content-Type:application/json
```

**Parameter Explanation** 
Send a list of attributes. If you do not want to filter by a list of attribute you may pass an empty list [] .
The accepted attributes are the following:

* temperature
* temperature_indoor
* temperature_outdoor_2m
* temperature_2m
* status
* active_energy_consumption
* active_power
* power_factor
* current
* voltage
* luminocity
* humidity
* radiation
* dew_point
* total_cloud_area
* snow_hour
* precipation_hour  
* rain rate          
* rain total
* wind_direction_10m
* wind_speed_10m
* sunshine_duration
* weather_conditions
* co2
* pressure
* active_persons
  
Exposed Call 
https://github.com/ubitech/entropy/blob/master/rest-api/src/main/java/eu/entropy/rest/repository/SensorRestController.java

**Response**: 

```
{
	"code": "SUCCESS",
	"message": "Sensor Data Steams activated at the specific building for the specified attributes",
	"returnobject": [{
		"uri": "http://entropy.euprojects.net/BuildingSpace/fuentealamo/Device/weather_pred/Sensor/pred_wu_fuentealamo/Property/temperature/monitoringType/LastValueMonitoring/frequency/minute1",
		"building_name": "fuentealamo",
                "stream_name": "Temperature in room 1.4"
	}, {
		"uri": "http://entropy.euprojects.net/BuildingSpace/fuentealamo/Device/energy_electricity/Sensor/578/Property/active_energy_consumption/monitoringType/LastValueMonitoring/frequency/minute10",
		"building_name": "fuentealamo",
                 "stream_name": "Temperature in room 1.5"
	}]
}
```
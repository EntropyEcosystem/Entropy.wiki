#### Get Sensor DataStream values

**Scope:** This functionality is used for getting observation values from a sensor.

**REST - API:** <http://server_IP_address/api/v1/observations/filter>

**POST body parameters**
```
{
   "sensor_data_stream_id": "string"
   "dateFrom": "string",
   "dateTo": "string"
}
```
**Headers**
```
"Authorization":"String"
"Content-Type": "application/json"
```

**Parameter Explanation**
  
**sensor_data_stream_id**: The unique URL id of a Sensor Data Stream  
**dateFrom**: date from in "dd/MM/yyyy" format (Optional - if empty please omit the parameter)  
**dateTo**: date to in "dd/MM/yyyy" format (Optional - if empty please omit the parameter)  

Exposed Call 
https://github.com/ubitech/entropy/blob/master/rest-api/src/main/java/eu/entropy/rest/repository/ObservationValueRestController.java

**Response**: 

```
{
  "code": "SUCCESS",
  "message": "A filter is applyid to Measurements Collection",
  "returnobject": "[{\"usedfor\":\"iot-energy:active_energy_consumption\",\"units\":\"watthour\",\"value\":1254435,\"timestamp\":1485584804393},{\"usedfor\":\"iot-energy:active_energy_consumption\",\"units\":\"watthour\",\"value\":1254458,\"timestamp\":1485588419862},{\"usedfor\":\"iot-energy:active_energy_consumption\",\"units\":\"watthour\",\"value\":1254482,\"timestamp\":1485592031286}]"
}
```
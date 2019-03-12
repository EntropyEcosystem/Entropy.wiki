#### Execute a Query 

**Scope:** This functionality is used for the execution of an ENTROPY data query in order to retrieve a dataset that can be used for an analysis process, the recommendation engine, or for providing information to the mobile applications and serious games.

**REST - API:** <http://server_IP_address/api/v1/query/executequery/{id}>

**GET parameters :** id 

**Parameter Explanation**

**id**: refers to a query id that is defined within the ENTROPY platform. It is a JSON Object that defines the filters and joins that should be applied to the entities of sensors, buildings, persons and Observation Values in order to come up with a dataset.  

The result of such a call is a Stream of JSONObjects that could be further analyzed by any analytic framework

```
[
    {
        "nameValuePairs": {
            "http://entropy-project.eu/BuildingSpace/iig_v2/Device/electricity/Sensor/common_electricity/Attribute/activePower/Property/active_power/monitoringType/AggregatedMonitoring/frequency/hour/function/sum": 239035.66666666666,
            "http://entropy-project.eu/BuildingSpace/iig_v2/Device/environment/Sensor/common_environment/Attribute/temperature/Property/temperature/monitoringType/AggregatedMonitoring/frequency/hour/function/sum": 23.242,
            "inDateTime": {
                "nameValuePairs": {
                    "$date": "2017-07-03T11:00:00.000Z"
                }
            }
        }
    },
    {
        "nameValuePairs": {
            "http://entropy-project.eu/BuildingSpace/iig_v2/Device/electricity/Sensor/common_electricity/Attribute/activePower/Property/active_power/monitoringType/AggregatedMonitoring/frequency/hour/function/sum": 271218.4,
            "http://entropy-project.eu/BuildingSpace/iig_v2/Device/environment/Sensor/common_environment/Attribute/temperature/Property/temperature/monitoringType/AggregatedMonitoring/frequency/hour/function/sum": 23.040000000000003,
            "inDateTime": {
                "nameValuePairs": {
                    "$date": "2017-07-03T10:00:00.000Z"
                }
            }
        }
    },
    {
        "nameValuePairs": {
            "http://entropy-project.eu/BuildingSpace/iig_v2/Device/electricity/Sensor/common_electricity/Attribute/activePower/Property/active_power/monitoringType/AggregatedMonitoring/frequency/hour/function/sum": 265680.4,
            "http://entropy-project.eu/BuildingSpace/iig_v2/Device/environment/Sensor/common_environment/Attribute/temperature/Property/temperature/monitoringType/AggregatedMonitoring/frequency/hour/function/sum": 22.78857142857143,
            "inDateTime": {
                "nameValuePairs": {
                    "$date": "2017-07-03T09:00:00.000Z"
                }
            }
        }
    }
]
```
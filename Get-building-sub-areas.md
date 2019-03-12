#### Get Building SubAreas

**Scope:** This functionality is used on behalf of the entropy - client in order to retrieve all sub areas of a specific building space

**REST - API:** <http://server_IP_address/api/v1/building/list/{building_name}>

**Headers**
```
"Authorization":"String"
"Content-Type": "application/json"
```

**Parameter Explanation**
**building_name** : name of the root building space
**Authentication** : Refers to a Authentication-token that is send on behalf of the entropy platform and gives authenticated access to specific resources depending on the person role. 

**Response**: 

```
{"code":"SUCCESS","returnobject":["DUDE","POLARIS"],"message":"Registered Building Spaces"}
```
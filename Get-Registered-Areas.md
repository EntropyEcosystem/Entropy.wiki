#### Get All Building Space Areas

**Scope:** This functionality is used on behalf of the entropy - client in order to retrieve all available buildings of the ENTROPY platform.

**REST - API:** <http://server_IP_address/api/v1/building/list>

**Headers**
```
"Authorization":"String"
"Content-Type": "application/json"
```

**Parameter Explanation**

**Authentication** : Refers to a Authentication-token that is send on behalf of the entropy platform and gives authenticated access to specific resources depending on the person role. 

Exposed Call 
https://github.com/ubitech/entropy/blob/master/rest-api/src/main/java/eu/entropy/rest/repository/BuildingSpaceRestController.java

**Response**: 

```
{
	"code": "SUCCESS",
	"returnobject": ["fuentealamo", "chemistry", "lotto1", "lotto2", "lotto3", "lanave", "test", "iig_v2", "mikado", "sierre_v2", "icare", "DUDE", "POLARIS"],
	"message": "Registered Building Spaces"
}
```
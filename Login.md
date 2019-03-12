#### Login as an Entropy end user

**Scope:** this functionality is used for the sign in of an existing user to the ENTROPY platform.if the user exists then the ENTROPY Platform returns an authentication token to the client (web app, android, personalized app or serious game) that gives him access to specific entropy resources depending on his role.

**REST - API:** <http://server_IP_address/api/v1/auth/login>

**POST body parameters**
```
{
     "username": "string",
     "password": "string"
}
```
**Parameter Explanation**  
**username**: The username of the end-user  
**password**: The password of the end-user  

**Response**: Authentication-token via header('Authorization')
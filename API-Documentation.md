## Endpoints without Auth
|URL|Endpoint|Type|
|--|--|--|
|/api/v1/login|Login  |POST|
|/api/v1/register|Register|POST

### /api/v1/login 

This endpoint is used to authenticate and generate a token for an already registered user.

#### Request
##### Header:
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```json
 {
	 username:"username"
	 password:"SHA-256 password"
 }
 ```

#### Response
This Endpoint can return following StatusCodes:
| Code | Name |Reason|
|--|--|--|
|  200|OK  |Successful Request|
|400|Bad Request| Malformed Request|
|500|Internal Server Error| Serverside Error



#### On Success

|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```json
 {
	 token:"Encoded JWT-Token"
 }
 ```


## Endpoints with Auth
|URL|Endpoint|Type|
|--|--|--|
|/api/v1/saveList  |Save List  |Post|
|/api/v1/getLists| Get All Lists|GET|
|/api/v1/getList/{id}|Get Specific List| GET|
|/api/v1/user/changePassword|Update User Password|PATCH|
|/api/v1/user/changeEmail|Update User Email | PATCH|
|/api/v1/user/delete|Delete User Data|DELETE|




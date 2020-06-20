## Endpoints without Auth
|URL|Endpoint|Type|
|--|--|--|
|/api/v1/login|Login  |POST|
|/api/v1/register|Register|POST|
|/api/v1/check/userAvailable/{username}|Check if Username is available|GET|
|/api/v1/check/emailAvailable/{email}|Check if Email is available|GET|

## /api/v1/login 
**Method: POST**
This endpoint is used to authenticate and generate a token for an already registered user.

#### Request
##### Header:
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```json
 {
	 "username":"string"
	 "password":"SHA-256 string"
 }
 ```

#### Response
This Endpoint can return following StatusCodes:
| Code | Name |Reason|
|--|--|--|
|  200|OK  |Successful Request|
|400|Bad Request| Malformed Request|
|500|Internal Server Error| Serverside Error



#### Status 200 Success
##### Header: 
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```json
 {
	 "token":"Encoded JWT-Token String"
 }
 ```
#### Status 400/500 Failure
##### Header: 
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```json
 {
	 "err_message":"string"
 }
 ```

## /api/v1/register
**Method: POST**
This endpoint is used to register a new user and generate authentification

#### Request
##### Header:
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```json
 {
	 "username_check":boolean	//callback of /api/v1/check/userAvailable/{id}
	 "email_check": boolean 		//callback of /api/v1/check/emailAvailable/{id}
	 "username":"string"
	 "email":"string"
	 "fist_name":"string"
	 "last_name":"string"
	 "password":"SHA-256 string"
 }
 ```

#### Response
This Endpoint can return following StatusCodes:
| Code | Name |Reason|
|--|--|--|
|  200|OK  |Successful Request|
|400|Bad Request| Malformed Request|
|409|Conflict|Username/Email already Exists or not Valid
|500|Internal Server Error| Serverside Error



#### Status 200 Success
##### Header: 
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```
 {
	 "token":"JWT-Token String"
 }
 ```

#### Status 409 Conflict
##### Header: 
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```
 {
	 "err_message":"string"
 	"email_check": boolean
 	"username_check": boolean
 }
 ```
 
#### Status 400/500 Failure
##### Header: 
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```
 {
	 "err_message":"string"
 }
 ```

## /api/v1/check/(userAvailable | emailAvailable)/{id}
**Method: GET**
This Endpoint is used to check if the Email/Username the Client is trying to register is available

#### Response:

| Code | Name |Reason|
|--|--|--|
|  200|OK  |Successful Request|
|400|Bad Request| Malformed Request|
|500|Internal Server Error| Serverside Error

#### Status 200 Success
##### Header:
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body: 
```
{
	"available": boolean
}
```

#### Status 400/500 Failure
##### Header: 
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```
 {
	 "err_message":"string"
 }
 ```

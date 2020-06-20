## Endpoints without Auth
|URL|Endpoint|Type|
|--|--|--|
|/api/v1/login|Login  |POST|
|/api/v1/register|Register|POST|
|/api/v1/check/userAvailable/{username}|Check if Username is available|GET|
|/api/v1/check/emailAvailable/{email}|Check if Email is available|GET|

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



#### Status 200 Success
##### Header: 
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```json
 {
	 token:"Encoded JWT-Token"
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
	 err_message:"error message"
 }
 ```

### /api/v1/register

This endpoint is used to register a new user and generate authentification

#### Request
##### Header:
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```json
 {
	 username_check:boolean	//callback of /api/v1/check/userAvailable/{id}
	 email_check: boolean 	//callback of /api/v1/check/emailAvailable/{id}
	 username:"username"
	 email:"email address"
	 fist_name:"first name"
	 last_name:"last_name"
	 password:"SHA-256 password"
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

 ```json
 {
	 token:"Encoded JWT-Token"
 }
 ```

#### Status 409 Conflict
##### Header: 
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```json
 {
	 err_message:"error message"
 	email_check: boolean
 	username_check: boolean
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
	 err_message:"error message"
 }
 ```

### /api/v1/check/(userAvailable | emailAvailable)/{id}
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
```json
{
	available: boolean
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
	 err_message:"error message"
 }
 ```
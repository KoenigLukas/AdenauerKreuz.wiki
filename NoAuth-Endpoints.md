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



#### Status 200 Success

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
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```json
 {
	 err_message:"error message"
 	emai:"ok/duplicate/invalid"
 	username:"ok/duplicate/invalid"
 }
 ```

#### Status 400/500 Failure
|Key|Value|
|-|-|
|Content-Type|application/json|

##### Body:

 ```json
 {
	 err_message:"error message"
 }
 ```
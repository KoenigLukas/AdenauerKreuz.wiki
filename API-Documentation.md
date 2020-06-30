## [NoAuth Endpoints](NoAuth-Endpoints)
|URL|Endpoint|Type|
|--|--|--|
|/api/v1/login|Login  |POST|
|/api/v1/register|Register|POST|
|/api/v1/check/userAvailable/{username}|Check if Username is available|GET|
|/api/v1/check/emailAvailable/{email}|Check if Email is available|GET|

## [Auth Endpoints](Auth-Endpoints)
|URL|Endpoint|Type|
|--|--|--|
|/api/v1/list/create|Create List  |POST|
|/api/v1/list/all| Get All Lists|GET|
|/api/v1/list/get/{id}|Get Specific List| GET|
|~~/api/v1/list/delete/{id}~~|~~Delete List~~|~~DELETE~~|
|/api/v1/list/entry/add|Add List Entry  |POST|
|/api/v1/list/entry/edit|Edit List Entry |PUT|
|/api/v1/list/entry/delete|Delete List Entry |DELETE|
|/api/v1/user/change/password|Update User Password|PATCH|
|/api/v1/user/change/email|Update User Email | PATCH|
|/api/v1/user/delete|Delete User Data|DELETE|




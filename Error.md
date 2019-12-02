## 1. Error 400: Bad Request

|Code|Description|Message|Data|
|-|-|-|-|
|40000|General purpose, <br/> usually for requests that causes <br/> error for Server (database error, format, ...)|`Can't handle request`|None|
|40001|This error occurs when a guest logs in with invalid username|`Invalid Username`|None|
|40002|This error occurs when a guest logs in with invalid username|`Invalid Password`|None|

## 2. Error 401: Unauthorized

|Code|Description|Message|Data|
|-|-|-|-|
|40101|This error occurs when a token has not been provided|`Unauthorized`|None|

## 3. Error 403: Fobbiden

|Code|Description|Message|Data|
|-|-|-|-|
|40301|This error occurs when a token has been provided but in a wrong format|`Fobbiden: Invalid Token`|None|
|40302|This error occurs when a token has been provided but expired|`Fobbiden: Token Expired`|None|

## 4. Error 404: Not Found

|Code|Description|Message|Data|
|-|-|-|-|
|40400|General purpose, <br/> usually for requests that call an API that doesn't exist|`Not Found`|None|
|40401|Can't find user by given Id|`User Not Found`|None|
|40402|Pagination Error: Can't find page|`Page Not Found`|`totalPages: <totalPages>`|

## 5. Error 500: Internal Server Error

|Code|Description|Message|Data|
|-|-|-|-|
|500|Response for errors are caused by server|`Internal Server Error`|None|

## 1. Error 400: Bad Request

|Code|Description|Message|Data|
|-|-|-|-|
|40000|General purpose, <br/> usually for requests that causes <br/> error for Server (database error, format, ...)|`Can't handle request`|None|
|40001|This error occurs when a guest logs in with invalid username|`Invalid Username`|None|
|40002|This error occurs when a guest logs in with invalid username|`Invalid Password`|None|
|40003|Input email is not valid because of wrong format|`Email is not valid`|None|
|40004|Unkown action for a route|`Unknown specified action`|`{ accepted: ['verify', 'approve', 'checkin'] }`|
|40005|Input base64 string is not valid|`Invalid base64 image`|None|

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
|40402|Pagination Error: Can't find page|`Page Not Found`|None|
|40403|Can't find guest by given guestId|`Guest Not Found`|None|
|40402|Can't find event by given eventId|`Event Not Found`|None|

## 5. Error 409: Conflick

|Code|Description|Message|Data|
|-|-|-|-|
|40901|Given email has been verified|`This email is already verified`|None|
|40902|Guest email has been registered|`This email is already registered with this event`|None|
|40903|Guest has been approved before|`This ticket is already approved with this event`|None|
|40904|Ticket has been checked in|`This ticket is already checked in with this event`|None|
|40905|Username has been already taken by another user|`Username has been taken`|None|
|40906|Email has been taken by another user|`Email has been taken`|None|


## 6. Error 500: Internal Server Error

|Code|Description|Message|Data|
|-|-|-|-|
|500|Response for errors are caused by server|`Internal Server Error`|None|

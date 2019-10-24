## 1. HTTP status code

|code|meaning|description|
|-|-|-|
|200|**Success**||
|400|**Bad Request**|request has wrong body data|
|401|**Unauthorized**|missing/expired/invalid access token|
|403|**Forbidden**|lack of permission to resource|
|404|**Not Found**|endpoint not found|
|405|**Method Not Allowed**|endpoint not allow such method|
|500|**Internal Server Error**|server can not handle error (not recommend)|

## 2. Success Response body
```json
{
  "data": {}
}
```
```json
{
  "data": []
}
```

## 3. Error Response body
```json
{
  "error": {
    "code": 40301,
    "message": "Invalid authorization",
    "data": {}
  }
}
```

NOTE: Error code is a 5-digit number that contain `HTTP status code` and 2-digit (defined in BE code)

Example: `40301` -> `403` + `01` -> Unauthorized
## 1. Login

**Endpoint:** `POST /auth/login`

**Header:**

|Key|Value|
|-|-|
|Content-type|application/json|

**Body:**

```
{
    "username": <username>,
    "password": <password>
}
```

**Response Data:**

|Code|Description|
|-|-|
|200|Return userId with token signature|

  Example data:
```
{
    "data": {
        "userId": <uid>,
        "token": <token>
    }
}
```
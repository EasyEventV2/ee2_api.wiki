## 1. Create new guest (register to join an event)

**Endpoint:** `POST /events/{eventId}/guests`

**Header:**

|Key|Value|
|-|-|
|Content-type|application/json|

**Body:**
```
{
	"userId": <userId if user logged in or null>,
	"guestInfo": 
	{
		"email": <userEmail or guestEmail>,
		"phone_number": <phone number>,
		"gender": <gender>,
		"major": <major>,
		"something": <something>
	}
}
```

**Response Data:**

|Code|Description|
|-|-|
|200|Saved Guest with info|

*Example response body:*
```
Updating...
```

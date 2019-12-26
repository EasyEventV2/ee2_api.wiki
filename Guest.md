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
{
    "data": {
        "savedGuest": {
            "ticket": {
                "code": null,
                "issue_at": null,
                "checkin_at": null
            },
            "user": <userId or null>,
            "_id": <guestId>,
            "event": <eventId>,
            "email": <email>,
            "info": {
                "gender": <gender>,
                "major": <major>,
                "something": <something>
            },
            "status": {
                "email_verified": <true if user verified account, false by default>
                "ticket_approved": false
            }
        }
    }
```

## 2. Get guest info

**Endpoint:** `GET /events/{eventId}/guests/{guestId}`

**Header:**

|Key|Value|
|-|-|
|Content-type|application/json|
|Authorization|Bearer <token>|

**Response Data:**

|Code|Description|
|-|-|
|200|Guest infomation|

*Example response body:*
```
{
    "data": {
        "info": {
            "gender": <gender>,
            "major": <major>,
            "something": <something>
        },
        "status": {
            "email_verified": <{Boolean} email verified status>,
            "ticket_approved": <{Boolean} ticket approved status>
        },
        "ticket": {
            "code": <ticket code or null>,
            "issue_at": <{Date}>,
            "checkin_at": <{Date}>
        },
        "user": <userId or null>,
        "_id": <guestId>,
        "event": <eventId>,
        "email": <guest email>
    }
}
```

**Response Data:**

|Code|Description|
|-|-|
|200|Saved Guest with info|

*Example response body:*
```
{
    "data": {
        "savedGuest": {
            "ticket": {
                "code": null,
                "issue_at": null,
                "checkin_at": null
            },
            "user": <userId or null>,
            "_id": <guestId>,
            "event": <eventId>,
            "email": <email>,
            "info": {
                "gender": <gender>,
                "major": <major>,
                "something": <something>
            },
            "status": {
                "email_verified": <true if user verified account, false by default>
                "ticket_approved": false
            }
        }
    }
```

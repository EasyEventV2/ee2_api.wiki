## 1. Get details of an event

**Endpoint:** `GET /events/{eventId}`

**Header:**

|Key|Value|
|-|-|
|Content-type|application/json|

**Response Data:**

|Code|Description|
|-|-|
|200|Return information of event by given Id|

*Example response body:*
```
{
    "data": {
        "contact": {
            "phone_number": "+84123456789",
            "email": "event-admin@gmail.com",
            "facebook": "fb.com/event",
            "website": "easy-event.com"
        },
        "location": {
            "place": "Easy-Event Building",
            "address": "Hanoi",
            "latitude": 21.021916,
            "longitude": 105.7840494
        },
        "category": [
            <categoryId>
        ],
        "_id": <eventId>,
        "name": "Easy Event",
        "description": "Easy Event",
        "start_time": "2020-05-18T16:00:00.000Z",
        "end_time": "2020-05-19T16:00:00.000Z"
    }
}
```

## 2. Get Guests list by EventId

**Endpoint:** `GET 'events/{eventId}/guests`

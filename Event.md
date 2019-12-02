## 1. Get details of an event

**Endpoint:** `GET /events/{eventId}`

**Query:** `p={number}` (pagination)
  - default: `p=1`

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
"data": {
        "totalPages": 6,
        "currentPage": 6,
        "itemsPerPage": 10,
        "totalItems": 2,
        "itemsList": [
            {
                "event": {
                    "contact": {
                        "phone_number": "+84123456789",
                        "email": "example@easy-event",
                        "facebook": "fb.com/ee2",
                        "website": "ee.net"
                    },
                    "location": {
                        "place": "Green Palace",
                        "address": "20 Hai Ba Trung, Hanoi",
                        "latitude": 21.021916,
                        "longitude": 105.7840494
                    },
                    "category": [
                        "5daef1080e604dd62340ef97"
                    ],
                    "name": "Google I/O Extended Hanoi 2020",
                    "description": "Party Event",
                    "start_time": <eventStartTime>,
                    "end_time": <eventEndTime>
                },
                "users": [
                    <userId>
                ],
                "name": <roleName>,
                "role": <roleId>
            },...
        ]
    }
}
```
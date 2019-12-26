## 1. Create new guest (register to join an event)

**Endpoint:** `POST /events/{eventId}/guests`

**Header:**

|Key|Value|
|-|-|
|Content-type|application/json|

**Body:**

**Response Data:**

|Code|Description|
|-|-|
|200|Return list of all public events|

*Example response body:*
```
{
    "data": {
        "totalPages": 1,
        "currentPage": 1,
        "itemsPerPage": 20,
        "totalItems": 5,
        "listItems": [
            {
                "category": [
                    {
                        "_id": <category_id>,
                        "value": <category_name>
                    }
                ],
                "_id": <event_id>",
                "name": <event_name>,
                "start_time": <{Timestamp} start_time>,
                "end_time": <{Timestamp} end_time>
            },
            {
                ...
            },
        ]
    }
}
```

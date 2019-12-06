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
            "phone_number": "+84123123123",
            "email": "googleio@gmail.com",
            "facebook": "fb.com/io",
            "website": "google.com"
        },
        "location": {
            "place": "Đại học Bách Khoa Hà Nội",
            "address": "1 Đại Cồ Việt, Bách Khoa, Hai Bà Trưng, Hà Nội",
            "latitude": 21.021916,
            "longitude": 105.7840494
        },
        "category": [
            "5daef1080e604dd62340ef97"
        ],
        "_id": "5daeec120e604dd62340ef8a",
        "name": "Google I/O Extended Hanoi 2020",
        "description": "Google IO 2020 features around 80 sessions, more than 3,000 developers, and over 100 demonstrations from developers showcasing their technologies. Talk shop with engineers building the next generation of web, mobile, and enterprise applications.",
        "start_time": "2020-05-18T16:00:00.000Z",
        "end_time": "2020-05-19T16:00:00.000Z"
    }
}
```
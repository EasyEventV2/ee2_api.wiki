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

  Data response fields:
  - `totalPages`: number of pages with pagination
  - `currentPage`: current page on pagination
  - `itemsPerPage`: number of item per page
  - `totalItems`: total items
  - `showingFrom`: first item's index on a page
  - `currentTotals`: number of items on current page
  - `itemsList`: `{Array}` list of items on current page

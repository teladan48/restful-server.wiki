### List
`GET /users`

**Response:**
```
200 (OK)
{
  "total": 51,
  "per_page": 15,
  "current_page": 1,
  "last_page": 4,
  "next_page_url": "http://localhost:8000/users?page=2",
  "prev_page_url": null,
  "from": 1,
  "to": 15,
  "data": [
    {
      "id": 1,
      "name": "Test User",
      "email": "test@teladan07.org",
      "location_lat": "12",
      "location_long": "11",
      "created_at": "2016-01-10 15:31:10",
      "updated_at": "2016-01-10 15:31:10"
    },
    ....
  ]
}
```

### View
`GET /users/{id}`

**Response:**
```
200 (OK)
{
  "id": 1,
  "name": "Test User",
  "email": "test@teladan07.org",
  "location_lat": "12",
  "location_long": "11",
  "created_at": "2016-01-10 15:31:10",
  "updated_at": "2016-01-10 15:31:10"
}
```


### List All User Location
`GET /users/locations`

**Response:**
```
200 (OK)
[
  {
    "id": 1,
    "name": "Test User",
    "email": "test@teladan07.org",
    "location_lat": "12",
    "location_long": "11",
    "created_at": "2016-01-10 15:31:10",
    "updated_at": "2016-01-10 15:31:10"
  },
  {
    "id": 2,
    "name": "Ms. Kallie Welch",
    "email": "assunta13@farrell.com",
    "location_lat": "27.796525",
    "location_long": "-122.717879",
    "created_at": "2016-01-10 14:58:26",
    "updated_at": "2016-01-10 14:58:26"
  },
  ....
]
```

### Update Current User Location
`PUT /users/{id}/location`

**Request Body:**
```
{
    "location_lat": "10",
    "location_long": "110"
}
```

**Response:**
```
200 (OK)
{
  "id": 1,
  "name": "Test User",
  "email": "test@teladan07.org",
  "location_lat": "10",
  "location_long": "110",
  "created_at": "2016-01-10 15:31:10",
  "updated_at": "2016-01-10 15:58:41"
}
```
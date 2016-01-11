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
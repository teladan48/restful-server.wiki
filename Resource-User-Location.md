### List All User Location
`GET /user-locations`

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
`PUT /user-locations/{id}`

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
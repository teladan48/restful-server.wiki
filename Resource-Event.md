### List
`GET /events`

### View
`GET /events/{id}`

### Create
`POST /events`

Request Body:
```
{
    "name": "Makan-Makan Reuni",
    "event_date": "2016-06-30 06:14:02",
    "event_description": "Yuk lama enggak ngumpul euy.",
    "location": "Ciwalk, Bandung"
}
```

Response:
```
200 (OK)

{
  "name": "Makan-Makan Reuni",
  "event_date": "2016-06-30 06:14:02",
  "event_description": "Yuk lama enggak ngumpul euy.",
  "location": "Ciwalk, Bandung",
  "user_id": 1,
  "updated_at": "2016-01-10 12:39:45",
  "created_at": "2016-01-10 12:39:45",
  "id": 41,
  "user": {
    "id": 1,
    "name": "Test User",
    "email": "test@teladan07.org",
    "location": null,
    "created_at": "2016-01-10 12:08:19",
    "updated_at": "2016-01-10 12:08:19"
  }
}
```


### Update
`PUT /events/{id}`

### Delete
`DELETE /events/{id}`
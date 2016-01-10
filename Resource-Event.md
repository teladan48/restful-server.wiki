### List
`GET /events`

**Response:**
```
200 (OK)
{
  "total": 28,
  "per_page": 15,
  "current_page": 1,
  "last_page": 2,
  "next_page_url": "http://localhost:8000/events?page=2",
  "prev_page_url": null,
  "from": 1,
  "to": 15,
  "data": [
    {
      "id": 1,
      "user_id": 2,
      "name": "Id ipsam sunt.",
      "event_date": "2016-01-17 00:01:43",
      "event_description": "Sint eum voluptas exercitationem magni. Aut maiores et quidem corporis quis. Non qui sit odio beatae aut.",
      "location": "8974 Cora Highway\nEast Isaias, CO 85626",
      "created_at": "2016-01-10 12:08:21",
      "updated_at": "2016-01-10 12:08:21",
      "user": {
        "id": 2,
        "name": "Princess Ritchie",
        "email": "ankunding.ruth@hotmail.com",
        "location": null,
        "created_at": "2016-01-10 12:08:21",
        "updated_at": "2016-01-10 12:08:21"
      }
    },

    ...
   ]
}
```

### View
`GET /events/{id}`

**Response:**
```
200 (OK)
{
    "id": 1,
    "user_id": 2,
    "name": "Id ipsam sunt.",
    "event_date": "2016-01-17 00:01:43",
    "event_description": "Sint eum voluptas exercitationem magni. Aut maiores et quidem corporis quis. Non qui sit odio beatae aut.",
    "location": "8974 Cora Highway\nEast Isaias, CO 85626",
    "created_at": "2016-01-10 12:08:21",
    "updated_at": "2016-01-10 12:08:21",
    "user": {
        "id": 2,
        "name": "Princess Ritchie",
        "email": "ankunding.ruth@hotmail.com",
        "location": null,
        "created_at": "2016-01-10 12:08:21",
        "updated_at": "2016-01-10 12:08:21"
    }
}
```

### Create
`POST /events`

**Request Body:**
```
{
    "name": "Makan-Makan Reuni",
    "event_date": "2016-06-30 06:14:02",
    "event_description": "Yuk lama enggak ngumpul euy.",
    "location": "Ciwalk, Bandung"
}
```

**Response:**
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

**Request Body:**
```
{
    "name": "Makan-Makan Reuni",
    "event_date": "2016-06-30 06:14:02",
    "event_description": "Yuk lama enggak ngumpul euy.",
    "location": "Ciwalk, Bandung"
}
```

**Response:**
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

### Delete
`DELETE /events/{id}`

**Response:**
```
200 (OK)
```
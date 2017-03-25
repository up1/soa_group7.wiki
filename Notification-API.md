## Get notification by User
Get notifications by User

### `GET /notifications`

#### URL Example http://127.0.0.1:9003/notifications?limit=2&page=0

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Params
```parameter
limit=20,
page=0
```

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json;charset=UTF-8"`

#### Body
```json
[
  {
    "id": 22,
    "userId": 1,
    "type": "reaction",
    "text": "665I442uLjF0KZL1yi9r",
    "thumbnail": "http://dummyimage.com/226x178.jpg/5fa2dd/ffffff",
    "checkStatus": 1,
    "time": 1490443440000,
    "notification": {
      "id": 22,
      "reaction_id": 22
    }
  },
  {
    "id": 44,
    "userId": 1,
    "type": "reaction",
    "text": "soBk8nhB3l45119b33b6",
    "thumbnail": "http://dummyimage.com/234x232.bmp/cc0000/ffffff",
    "checkStatus": 1,
    "time": 1490443440000,
    "notification": {
      "id": 44,
      "reaction_id": 44
    }
  }
]
```

---

## POST Create Notifications
Create new Notifications

### `POST /notifications/create`
**NOT VISIBLE TO OUTSIDE**

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Body
```json
[
  {
    
    "userId": 1,
    "type": "reaction",
    "text": "0y2cYXh7R1518tT5Ej99",
    "thumbnail": "http://dummyimage.com/220x192.bmp/cc0000/ffffff",
    "notification": {
      "reaction_id": 2
    }
  },
  {
    
    "userId": 1,
    "type": "followed_by",
    "text": "A809F80F70qc4ZN8S2ky",
    "thumbnail": "http://dummyimage.com/200x197.bmp/cc0000/ffffff",
	"notification": {
      "userId": 2
    }
  }
 ]
```

### Response
* `Status: 201`

---

## Put Update Notifications
Put Update Notifications

### `PUT /notifications/update`
**NOT VISIBLE TO OUTSIDE**

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Body
```json
[
  {
    "id": 127,
    "userId": 1,
    "type": "reaction",
    "text": "kkkkkkkkkkkkkkkkkkkk",
    "thumbnail": "http://dummyimage.com/220x192.bmp/cc0000/ffffff",
    "checkStatus": 0,
    "notification_id": 114,
    "notification": {
      "id": 114,
      "reaction_id": 11111
    }
  },
  {
    "id": 128,
    "userId": 1,
    "type": "followed_by",
    "text": "gggggggggggggggggggggg",
    "thumbnail": "http://dummyimage.com/200x197.bmp/cc0000/ffffff",
    "checkStatus": 0,
    "notification_id": 110,
    "notification": {
      "id": 110,
      "userId": 111111
    }
  }
 ]
```

### Response
* `Status: 200`

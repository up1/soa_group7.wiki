## Get notification
Get notifications

### `GET /notifications`

#### URL Example http://127.0.0.1:9003/notifications?limit=2&page=0

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### params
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

## Make comment notification
Make new comment notifications

### `POST /notifications/comment`
**NOT VISIBLE TO OUTSIDE**

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Body
```json
{
    "to": 1,
    "comment_id": 1
}
```
`to` => POST_ID

### Response
* `Status: 201`

---

## Make reaction notification
Make new reaction notifications

### `POST /notifications/reaction`
**NOT VISIBLE TO OUTSIDE**

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Body
```json
{
    "to": 1,
    "reaction_id": 1
}
```
`to` => POST_ID

### Response
* `Status: 201`

---

## Make follow notification
Make new follow notifications

### `POST /notifications/follow`
**NOT VISIBLE TO OUTSIDE**

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Body
```json
{
    "to": 1
}
```
`to` => USER_ID that followed

### Response
* `Status: 201`

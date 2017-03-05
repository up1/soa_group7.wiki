## Get notification
Get notifications

### `GET /notifications`

#### Header
* `Content-Type`: `"application/json"`
* `Accept`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Body
```json
{
    "limit": 20,
    "next": 20
}
```

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json;charset=UTF-8"`

#### Body
```json
{
    "notifications": [
      {
          "id": 1,
          "type": "comment",
          "text": "Jack comment on your photo 'beautiful'",
          "thumbnail": {
              "url": "path/to/picture",
              "width": 612,
              "height": 612
          },
          "from": {
              "post_id": 1,
              "comment_id": 1
          },
      },
      {
          "id": 2,
          "type": "reaction",
          "text": "Jack like your photo",
          "thumbnail": {
              "url": "path/to/picture",
              "width": 612,
              "height": 612
          },
          "from": {
              "post_id": 1,
              "reaction_id": 1
          },
      },
      {
          "id": 3,
          "type": "followed_by",
          "text": "Jack start following you",
          "thumbnail": {
              "url": "path/to/picture",
              "width": 612,
              "height": 612
          },
          "from": {
              "id": 66,
              "profile_picture": "path/to/picture",
              "display_name": "Jack"
          },
      },
    ]
}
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

## Get notification by User
Get notifications by User

### `GET /notifications`

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Query Parameters
* `?page=Integer` current page (start at 0)
* `?size=Integer` limit fetch post count
* `?offset=Integer` offset start to fetch post

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json"`

#### Body
```javascript
{
    "content": [
        {
            "id": Integer,
            "type": "comment",
            "text": String,
            "thumbnail": String, // path to post picture
            "from": {
                "post_id": Integer,
                "comment_id": String
            },
        },
        {
            "id": Integer,
            "type": "reaction",
            "text": String,
            "thumbnail": String, // path to post picture
            "from": {
                "post_id": Integer,
                "reaction_id": Integer
            },
        },
        {
            "id": Integer,
            "type": "followed_by",
            "text": String
            "from": {
                "id": Integer,
                "username": String,
                "display_name": String,
                "profile_picture": String // path to profile picture
            },
        },
        ...
    ],
    "first": Boolean, // is first page
    "last": Boolean, // is last page
    "totalPages": Integer, // total page
    "totalElements": Integer, // total elements
    "size": Integer, // request size
    "number": Integer, // request page
    "numberOfElements": Integer // returned count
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
```javascript
{
    "to": Integer,
    "comment_id": Integer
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
```javascript
{
    "to": Integer,
    "reaction_id": Integer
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
```javascript
{
    "to": Integer
}
```
`to` => USER_ID that followed

### Response
* `Status: 201`

---

## Read Notifications
Update read notifications state

### `POST /notifications/read`

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Body
```javascript
{
    "ids": Integer[]
}
```

### Response
* `Status: 200`

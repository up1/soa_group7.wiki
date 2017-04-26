## Get comments
Get comments of post

### `GET /posts/{post_id}/comments`

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json"`

#### Body
```javascript
{
    "content": [
        {
            "_id": String,
            "text": String,
            "user": {
                "id": Integer,
                "username": String,
                "display_name": String,
                "profile_picture": String // path to profile picture
            },
            "createdAt": Date,
            "updatedAt": Date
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
`form` Can be both User detail or `post_id`

---

## Comment on post
Comment on post

### `POST /posts/{post_id}/comments`

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Body
```javascript
{
    "text": String
}
```

### Response
* `Status: 201`

#### Header
* `Content-Type: "application/json"`

#### Body
```javascript
{
    "_id": String,
    "text": String,
    "user": {
        "id": Integer,
        "username": String,
        "display_name": String,
        "profile_picture": String // path to profile picture
    },
    "createdAt": Date,
    "updatedAt": Date
}
```

---

## Edit comment
Edit comment on post

### `PUT /posts/{post_id}/comments/{comment_id}`

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Body
```json
{
    "text": "update comment"
}
```

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json"`

#### Body
```javascript
{
    "_id": String,
    "text": String,
    "user": {
        "id": Integer,
        "username": String,
        "display_name": String,
        "profile_picture": String // path to profile picture
    },
    "createdAt": Date,
    "updatedAt": Date
}
```

---

## Delete comment
Delete comment.

### `DELETE /posts/{post_id}/comments/{comment_id}`

#### Header
* `Authorization`: `Bearer <ACCESS_TOKEN>`

### Response
* `Status: 200`

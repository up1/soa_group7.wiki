## Get comments
Get comments of post

### `GET /posts/{post_id}/comments`

#### Header
* `Accept`: `"application/json"`

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json;charset=UTF-8"`

#### Body
```json
[
      {
    "_id": "58e1e9e8ee063f0c641c2ef1",
    "createdAt": "2017-04-03T06:21:28.789Z",
    "updatedAt": "2017-04-03T06:31:57.494Z",
    "text": "Hello Update",
    "userId": 1,
    "postId": 123456,
    "__v": 0
  }
    ]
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
```json
{
    "text": "new comment"
}
```

### Response
* `Status: 201`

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

---

## Delete comment
Delete comment.

### `DELETE /posts/{post_id}/comments/{comment_id}`

#### Header
* `Authorization`: `Bearer <ACCESS_TOKEN>`

### Response
* `Status: 200`

## Get comments
Get comments of post

### `GET /posts/{post_id}/comments`

#### Header
* `Accept`: `"application/json"`

#### Query Parameters
* `?access_token=ACCESS_TOKEN`

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json;charset=UTF-8"`

#### Body
```json
{
    "comments": [
      {
          "id": 420,
          "created_time": 1280780324,
          "text": "Really amazing photo!",
          "thumbnail": {
              "url": "path/to/picture",
              "width": 612,
              "height": 612
          },
          "from": {
              "id": 1,
              "profile_picture": "path/to/picture",
              "display_name": "test",
          },

      }
    ]
}
```
`form` Can be both User detail or `post_id`

---

## Comment on post
Comment on post

### `POST /posts/{post_id}/comments`

#### Header
* `Content-Type`: `"application/json"`

#### Query Parameters
* `?access_token=ACCESS_TOKEN`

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

#### Query Parameters
* `?access_token=ACCESS_TOKEN`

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

#### Query Parameters
* `?access_token=ACCESS_TOKEN`

### Response
* `Status: 200`

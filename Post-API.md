## View post feed
View post feed.

### `GET /posts`

#### Header
* `Content-Type`: `"application/json"`
* `Accept`: `"application/json"`

#### Query Parameters
* `?access_token=ACCESS_TOKEN`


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
  "posts":[
    {
      "id": 1,
      "type": "image",
      "comments": 4,
      "caption": "post caption",
      "reactions": 2,
      "created_time": 1279340983,
      "image": {
          "url": "path/to/picture",
          "width": 612,
          "height": 612
      },
      "user": {
          "id": 2,
          "profile_picture": "path/to/picture",
          "display_name": "aaa"
      }
    },
    {
      "id": 2,
      "type": "video",
      "comments": 0,
      "caption": "post caption",
      "reactions": 3,
      "created_time": 1279340683,
      "video":{
          "url": "path/to/video",
          "length": 12345678,
          "width": 612,
          "height": 612,
          "thunbnail": {
              "url": "path/to/picture",
              "width": 612,
              "height": 612
          }
      },
      "user":{
          "id": 2,
          "profile_picture": "path/to/picture",
          "display_name": "aaa"
      }
    }
  ]
}
```

---

## Create new post
Create new post

### `POST /posts`

#### Header
* `Content-Type`: `"application/json"`

#### Query Parameters
* `?access_token=ACCESS_TOKEN`

#### Body
```json
{
    "type": "image",
    "caption": "post caption",
    "created_time": 1279340983,
    "data": "path/to/media"
}
```
`data` Contain the path to image or video (media).

### Response
* `Status: 201`

---

## View post
View post detail.

### `GET /posts/{id}`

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
    "id": 1,
    "type": "image",
    "comments": 4,
    "caption": "post caption",
    "reactions": 2,
    "created_time": 1279340983,
    "image": {
        "url": "path/to/picture",
        "width": 612,
        "height": 612
    },
    "user":{
        "id": 2,
        "profile_picture": "path/to/picture",
        "display_name": "aaa"
    }
}
```

---

## Edit post
Update post caption.

### `PUT /posts/{id}`

#### Header
* `Content-Type`: `"application/json"`

#### Query Parameters
* `?access_token=ACCESS_TOKEN`

#### Body
```json
{
    "caption": ""
}
```

### Response
* `Status: 200`

---

## Delete post
Delete post.

### `DELETE /posts/{id}`

#### Query Parameters
* `?access_token=ACCESS_TOKEN`

### Response
* `Status: 200`

## View post feed
View post feed.

### `GET /posts`

#### Header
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
            "type": "(image|video)",
            "media": String, // path to media (image or video)
            "caption": String,
            "created_time": Date,
            "user": {
                "id": Integer,
                "username": String,
                "display_name": String,
                "profile_picture": String // path to profile picture
            }
            "comments": {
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
            "reactions": {
                "like": Integer,
                "haha": Integer,
                "type": Integer,
                ...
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

## Create new post
Create new post

### `POST /posts`

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Body
```javascript
{
    "type": "(image|video)",
    "caption": String,
    "media": File, // as base64 (images/png,jpeg,gif, video/...)
}
```

### Response
* `Status: 201`

#### Header
* `Content-Type: "application/json"`

### Body
```javascript
{
    "id": Integer,
    "type": "(image|video)",
    "media": String, // path to media (image or video)
    "caption": String,
    "created_time": Date,
    "user": {
        "id": Integer,
        "username": String,
        "display_name": String,
        "profile_picture": String // path to profile picture
    }
    "comments": {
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
    "reactions": {
        "like": Integer,
        "haha": Integer,
        "type": Integer,
        ...
    },
}
```

---

## View post
View post detail.

### `GET /posts/{id}`

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json"`

#### Body
```javascript
{
    "id": Integer,
    "type": "(image|video)",
    "media": String, // path to media (image or video)
    "caption": String,
    "created_time": Date,
    "user": {
        "id": Integer,
        "username": String,
        "display_name": String,
        "profile_picture": String // path to profile picture
    }
    "comments": {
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
    "reactions": {
        "like": Integer,
        "haha": Integer,
        "type": Integer,
        ...
    },
}
```

---

## Edit post
Update post caption.

### `PUT /posts/{id}`

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Body
```json
{
    "caption": ""
}
```

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json"`

#### Body
```javascript
{
    "id": Integer,
    "type": "(image|video)",
    "media": String, // path to media (image or video)
    "caption": String,
    "created_time": Date,
    "user": {
        "id": Integer,
        "username": String,
        "display_name": String,
        "profile_picture": String // path to profile picture
    }
    "comments": {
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
    "reactions": {
        "like": Integer,
        "haha": Integer,
        "type": Integer,
        ...
    },
}
```

---

## Delete post
Delete post.

### `DELETE /posts/{id}`

#### Header
* `Authorization`: `Bearer <ACCESS_TOKEN>`

### Response
* `Status: 200`

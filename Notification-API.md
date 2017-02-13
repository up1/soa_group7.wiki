# Notification API

## Get notification
Get notifications

### `GET /notifications`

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


## Make notificaiton
Make new notifications

### `POST /notifications`
**NOT VISIBLE TO OUTSIDE**

#### Header
* `Content-Type`: `"application/json"`

#### Query Parameters
* `?access_token=ACCESS_TOKEN`

#### Body
- Make comment notification
```json
{
    "type": "comment",
    "from": {
        "post_id": 1,
        "comment_id": 1
    }
}
```
- Make reaction notification
```json
{
    "type": "reaction",
    "from": {
        "post_id": 1,
        "reaction_id": 1
    }
}
```
- Make followed_by notification
```json
{
    "type": "followed_by",
    "from": {
        "id": 66,
    }
}
```

### Response
* `Status: 201`

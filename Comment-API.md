# Comment API

## `GET posts/{id}/comments`

Get comments of post
* `Accept`: `"application/json"`
* `?access_token=ACCESS_TOKEN`

===
### Example response
* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
```json
{
    "data": [
    {
        "created_time": "1280780324",
        "text": "Really amazing photo!",
        "from": {
            "display_name": "test",
            "profile_picture": "",
            "id": 1,
            "full_name": "test test"
        },
        "id": "420"
    },
    ...
    ]
}
```


## `POST posts/{id}/comments`

Comment on post
* `Content-Type`: `"application/json"`
* `?access_token=ACCESS_TOKEN`
```json
{"text":"aaa"}
```

===
### Example response
* `Status: 200`

## `PUT posts/{id}/comments`

Edit comment on post
* `Content-Type`: `"application/json"`
* `?access_token=ACCESS_TOKEN`
```json
{"text":"aaa"}
```

===
### Example response
* `Status: 200`

## `DELETE posts/{id}/comments`

Delete comment.
* `?access_token=ACCESS_TOKEN`

===
### Example response
* `Status: 200`
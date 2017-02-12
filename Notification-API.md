# Notification API

## `GET notifications`

Get notifications
* `Content-Type`: `"application/json"`
* `Accept`: `"application/json"`
* `?access_token=ACCESS_TOKEN`
```json
{"limit":20}
```

===
### Example response
* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
```json
{
    "data": [
    {
        "text": "Jack like your photo",
        "image": {"url":"","width":612,"height":612},
        "user": {
            "display_name": "jack",
            "full_name": "Jack Ma",
            "profile_picture": "",
            "id": "66"
        },
      "id": 420
    },
    ...
    ]
}
```


## `POST notifications`

**NOT VISIBLE OUTSIDE**

Make new notifications
* `Content-Type`: `"application/json"`
* `?access_token=ACCESS_TOKEN`
```json
{
    "type": "reaction",
    "target": "post",
    "id": $POST_ID || $USER_ID
}
```

===
### Example response
* `Status: 200`

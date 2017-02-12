# Reaction API

## `GET posts/{id}/reacts`

Get reactions of post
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
        "type": "like",
        "user": {
            "display_name": "jack",
            "profile_picture": "",
            "full_name": "Jack Ma",
            "id": "66"
        }
    },
    ...
    ]
}
```


## `POST posts/{id}/reacts`

React to post
* `Content-Type`: `"application/json"`
* `?access_token=ACCESS_TOKEN`
```json
{"type":"haha"}
```

===
### Example response
* `Status: 200`

## `PUT posts/{id}/reacts`

Update react on post
* `Content-Type`: `"application/json"`
* `?access_token=ACCESS_TOKEN`
```json
{"type":"haha"}
```

===
### Example response
* `Status: 200`

## `DELETE posts/{id}/reacts`

Delete Reaction.
* `?access_token=ACCESS_TOKEN`

===
### Example response
* `Status: 200`
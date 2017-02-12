# User API

## `GET /users/self`

Get information about the owner of the `access_token`.
* `Accept`: `"application/json"`
* `?access_tokem=ACCESS_TOKEN`

===
### Example response
* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
```json
{
    "data": {
        "id": 1,
        "full_name": "test test",
        "bio": "",
        "profile_picture": "",
        "display_name": "test",
        "counts": {
            "follows": 420,
            "followed_by": 3410
        }
    }
}
```

## `PUT /users/self`

Edit information about the owner of the `access_token`.
* `Content-Type`: `"application/json"`
* `Accept`: `"application/json"`
* `?access_tokem=ACCESS_TOKEN`

```json
{
    "full_name": "test test",
    "bio": "",
    "profile_picture": "",
    "display_name": "test"
}
```
===
### Example response
* `Status: 200`

## `GET /users/{id}`

Get information about a user.
* `Accept`: `"application/json"`
* `?access_tokem=ACCESS_TOKEN`

===
### Example response
* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
```json
{
    "data": {
        "id": 1,
        "full_name": "test test",
        "bio": "",
        "profile_picture": "",
        "display_name": "test",
        "counts": {
            "follows": 420,
            "followed_by": 3410
        }
    }
}
```

## `GET /users/search`

Get a list of users matching the query.
* `Accept`: `"application/json"`
* `?access_tokem=ACCESS_TOKEN`
* `?query=aaa`

===
### Example response
* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
```json
{
    "data": [
    {
        "id": 2,
        "full_name": "aaa bbb",
        "profile_picture": "",
        "display_name": "test"
    },
    {
        "id": 3,
        "full_name": "aaa ccc",
        "profile_picture": "",
        "display_name": "aaac"
    }]
}
```
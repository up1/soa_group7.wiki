# Follow API
## `GET users/self/follows`

Get the list of users this user follows.
* `Accept`: `"application/json"`
* `?access_tokem=ACCESS_TOKEN`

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

## `GET users/self/followed_by`

Get the list of users this user is followed by.
* `Accept`: `"application/json"`
* `?access_tokem=ACCESS_TOKEN`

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

## `GET users/{id}/follows`

Get the list of users this user follows.
* `Accept`: `"application/json"`
* `?access_tokem=ACCESS_TOKEN`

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

## `GET users/{id}/followed_by`

Get the list of users this user is followed by.
* `Accept`: `"application/json"`
* `?access_tokem=ACCESS_TOKEN`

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
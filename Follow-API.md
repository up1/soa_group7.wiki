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

## `GET users/{id}/relationship`

Get information about a relationship to another user.

* `Accept`: `"application/json"`
* `?access_tokem=ACCESS_TOKEN`

===
### Example response
* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`

`outgoing_status` Your relationship to the user. Can be 'follows', 'none'.

`incoming_status` A user's relationship to you. Can be 'followed_by', 'none'.

```json
{
    "data": {
        "outgoing_status": "none",
        "incoming_status": "followed_by"
    }
}
```

## `POST users/{id}/relationship`

Modify the relationship between the current user and the target user.

* `Accept`: `"application/json"`
* `?access_tokem=ACCESS_TOKEN`
* `Content-Type`: `"application/json"`
```json
{
    "action": "follow"
}
```

===
### Example response
* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
```json
{
    "data": {
        "outgoing_status": "follow"
    }
}
```
## Get following
Get the list of users this user follows.

### `GET /users/self/follows`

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
    "users": [
        {
            "id": 1,
            "profile_picture": "path/to/picture",
            "display_name": "mynickname"
        },
        {
            "id": 2,
            "profile_picture": "path/to/picture",
            "display_name": "mynickname"
        }
    ]
}
```

---

## Get follower
Get the list of users this user is followed by.

### `GET /users/self/followed_by`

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
    "users": [
        {
            "id": 1,
            "profile_picture": "path/to/picture",
            "display_name": "mynickname"
        },
        {
            "id": 2,
            "profile_picture": "path/to/picture",
            "display_name": "mynickname"
        }
    ]
}
```

---

## Get following of user
Get the list of users of {id} user follows.

### `GET /users/{id}/follows`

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
    "users": [
        {
            "id": 1,
            "profile_picture": "path/to/picture",
            "display_name": "mynickname"
        },
        {
            "id": 2,
            "profile_picture": "path/to/picture",
            "display_name": "mynickname"
        }
    ]
}
```

---

## Get follower of user
Get the list of users of {id} user is followed by.

### `GET /users/{id}/followed_by`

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
    "users": [
        {
            "id": 1,
            "profile_picture": "path/to/picture",
            "display_name": "mynickname"
        },
        {
            "id": 2,
            "profile_picture": "path/to/picture",
            "display_name": "mynickname"
        }
    ]
}
```

---

## Get relationship
Get information about a relationship to another user.

### `GET /users/{id}/relationship`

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
    "outgoing_status": "none",
    "incoming_status": "followed_by"
}
```
`outgoing_status` Your relationship to the user. Can be `followed` or `none`.<br>
`incoming_status` A user's relationship to you. Can be `followed_by` or `none`.

---

## Modify relationship
Modify the relationship between the current user and the target user.

### `POST /users/{id}/relationship`

#### Header
* `Accept`: `"application/json"`
* `Content-Type`: `"application/json"`

#### Query Parameters
* `?access_token=ACCESS_TOKEN`

#### Body
```json
{
    "action": "follow"
}
```
`action` Action to modify the relationship between you and the target user. Can be `follow` or `unfollow`.

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json;charset=UTF-8"`

#### Body
```json
{
    "outgoing_status": "follow"
}
```
`outgoing_status` Your relationship to the user. Can be `followed` or `none`.

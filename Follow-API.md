## Get following
Get the list of users this user follows.

### `GET /users/self/follows`

#### Header
* `Accept`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json"`

#### Body
```javascript
[
    {
        "id": Integer,
        "username": String,
        "display_name": String,
        "profile_picture": String // path to profile picture
    },
    ...
]
```

---

## Get follower
Get the list of users this user is followed by.

### `GET /users/self/followed_by`

#### Header
* `Authorization`: `Bearer <ACCESS_TOKEN>`

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json"`

#### Body
```javascript
[
    {
        "id": Integer,
        "username": String,
        "display_name": String,
        "profile_picture": String // path to profile picture
    },
    ...
]
```

---

## Get following of user
Get the list of users of {id} user follows.

### `GET /users/{id}/follows`

#### Header
* `Authorization`: `Bearer <ACCESS_TOKEN>`

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json`

#### Body
```javascript
[
    {
        "id": Integer,
        "username": String,
        "display_name": String,
        "profile_picture": String // path to profile picture
    },
    ...
]
```

---

## Get follower of user
Get the list of users of {id} user is followed by.

### `GET /users/{id}/followed_by`

#### Header
* `Authorization`: `Bearer <ACCESS_TOKEN>`

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json"`

#### Body
```javascript
[
    {
        "id": Integer,
        "username": String,
        "display_name": String,
        "profile_picture": String // path to profile picture
    },
    ...
]
```

---

## Get relationship
Get information about a relationship to another user.

### `GET /users/{id}/relationship`

#### Header
* `Authorization`: `Bearer <ACCESS_TOKEN>`

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json"`

#### Body
```javascript
{
    "outgoing_status": "(followed|none)",
    "incoming_status": "(followed_by|none)"
}
```
`outgoing_status` Your relationship to the user. Can be `followed` or `none`.<br>
`incoming_status` A user's relationship to you. Can be `followed_by` or `none`.

---

## Modify relationship
Modify the relationship between the current user and the target user.

### `POST /users/{id}/relationship`

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Body
```javascript
{
    "action": "(follow|unfollow)"
}
```
`action` Action to modify the relationship between you and the target user. Can be `follow` or `unfollow`.

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json"`

#### Body
```javascript
{
    "outgoing_status": "(followed|none)"
}
```
`outgoing_status` Your relationship to the user. Can be `followed` or `none`.

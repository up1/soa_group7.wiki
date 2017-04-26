## Register user
Register a new user (include profile in body)

### `POST /users`

#### Header
* `Content-Type`: `"application/json"`

#### Body
```javascript
{
    "username": String,
    "password": String,
    "display_name": String
    "full_name": String,
    "bio": String, // OPTIONAL
    "profile_picture": File // OPTIONAL, as base64 (images/png,jpeg,gif)
}
```

### Response
* `Status: 201`

#### Body
```javascript
{
    "id": Integer,
    "username": String,
    "display_name": String,
    "profile_picture": String, // path to profile picture
    "full_name": String,
    "bio": String,
    "role": "(ADMIN|USER)"
    "follows": Integer,
    "followed_by": Integer,
    "post_count": Integer
}
```

---

## View my profile
Get information about the owner of the `access_token`.

### `GET /users/self`

#### Header
* `Authorization`: `Bearer <ACCESS_TOKEN>`

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json"`

#### Body
```javascript
{
    "id": Integer,
    "username": String,
    "display_name": String,
    "profile_picture": String, // path to profile picture
    "full_name": String,
    "bio": String,
    "role": "(ADMIN|USER)"
    "follows": Integer,
    "followed_by": Integer,
    "post_count": Integer
}
```

---

## Edit my profile
Edit information about the owner of the `access_token`.

### `PUT /users/self`

#### Header
* `Content-Type`: `"application/json"`
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Body
```javascript
{
    "display_name": String
    "full_name": String,
    "bio": String,
    "profile_picture": String // as base64 (images/png,jpeg,gif)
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
    "username": String,
    "display_name": String,
    "profile_picture": String, // path to profile picture
    "full_name": String,
    "bio": String,
    "role": "(ADMIN|USER)"
    "follows": Integer,
    "followed_by": Integer,
    "post_count": Integer
}
```

---

## View user profile
Get information about a user.

### `GET /users/{id}`

#### Header
* `Authorization`: `Bearer <ACCESS_TOKEN>`

### Response
* `Status: 200`

#### header
* `Content-Type: "application/json"`

#### Body
```javascript
{
    "id": Integer,
    "username": String,
    "display_name": String,
    "profile_picture": String, // path to profile picture
    "full_name": String,
    "bio": String,
    "role": "(ADMIN|USER)"
    "follows": Integer,
    "followed_by": Integer,
    "post_count": Integer
}
```

---

## Search User
Get a list of users matching the query name.

### `GET /users/search`

#### Header
* `Authorization`: `Bearer <ACCESS_TOKEN>`

#### Query Parameters
* `?name=aaa` Search in full_name and display_name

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
        "profile_picture": String, // path to profile picture
        "full_name": String,
        "bio": String,
        "role": "(ADMIN|USER)"
        "follows": Integer,
        "followed_by": Integer,
        "post_count": Integer
    },
    ...
]
```

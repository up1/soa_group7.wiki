## Login (Request ACCESS_TOKEN)
Login with `email` and `password`

### `POST /auth`

#### Header
* `Content-Type`: `"application/json"`

#### Body
```javascript
{
    "username": String,
    "password": String
}
```

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json"`

#### Body
```javascript
{
    "access_token": String, // JWT_TOKEN
    "user": {
        "id": Integer,
        "display_name": String,
        "profile_picture": String, // path to profile picture
        "full_name": String,
        "bio": String,
        "role": "(ADMIN|USER)"
        "follows": String,
        "followed_by": String,
        "post_count": String,
    }
}
```

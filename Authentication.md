# Authentication API

## Register user
Register a new user (include profile in body)

### `POST /auth/register`

#### Header
* `Content-Type`: `"application/json"`
* `Accept`: `"application/json"`

#### Body
```json
{
    "email": "oh.look@it.go",
    "password": "123456",
    "full_name": "test test",
    "bio": "",
    "profile_picture": "path/to/picture",
    "display_name": "test"
}
```

### Response
* `Status: 201`

===

## Login (Request ACCESS_TOKEN)
Login with `email` and `password`

### `POST /auth`

#### Header
* `Content-Type`: `"application/json"`
* `Accept`: `"application/json"`

#### Body
```json
{
    "email": "oh.look@it.go",
    "password": "123456"
}
```

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json"`

#### Body
```json
{
    "access_token": "JWT_TOKEN",
    "user": {
        "id": 1,
        "full_name": "first last",
        "bio": "my bio",
        "profile_picture": "path/to/picture",
        "display_name": "mynickname",
        "counts": {
            "follows": 420,
            "followed_by": 3410
        }
    }
}
```

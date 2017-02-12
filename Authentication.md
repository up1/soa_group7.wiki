# Authentication API

## `POST auth/register`

Register user

### Header
* `Content-Type`: `"application/json"`
* `Accept`: `"application/json"`

Include profile data in the body:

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

===
### Example response
* `Status: 201`

## `POST auth`

Login with `email` and `password`

### Header
* `Content-Type`: `"application/json"`
* `Accept`: `"application/json"`

```json
{
    "email": "oh.look@it.go",
    "password": "123456"
}
```

===
### Example response
* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
```json
{
    "access_token": "JWT_TOKEN",
    "user": {
        "id": 1,
        "full_name": "test test",
        "bio": "",
        "profile_picture": "path/to/picture",
        "display_name": "test"
    }
}
```

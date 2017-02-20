## Register user
Register a new user (include profile in body)

### `POST /users/register`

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

---

## View my profile
Get information about the owner of the `access_token`.

### `GET /users/self`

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
```

---

## Edit my profile
Edit information about the owner of the `access_token`.

### `PUT /users/self`

#### Header
* `Content-Type`: `"application/json"`

#### Query Parameters
* `?access_token=ACCESS_TOKEN`

#### Body
```json
{
    "full_name": "test test",
    "bio": "",
    "profile_picture": "",
    "display_name": "test"
}
```

### Response
* `Status: 200`

---

## View user profile
Get information about a user.

### `GET /users/{id}`

#### Header
* `Accept`: `"application/json"`

#### Query Parameters
* `?access_token=ACCESS_TOKEN`

### Response
* `Status: 200`

#### header
* `Content-Type: "application/json;charset=UTF-8"`

#### Body
```json
{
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
```

---

## Search User
Get a list of users matching the query name.

### `GET /users/search`

#### Header
* `Accept`: `"application/json"`

#### Query Parameters
* `?access_token=ACCESS_TOKEN`
* `?name=aaa` Search in full_name and display_name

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

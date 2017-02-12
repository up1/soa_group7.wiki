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

## `PUT /users/self`

Edit information about the owner of the `access_token`.
* `Content-Type`: `"application/json"`
* `?access_token=ACCESS_TOKEN`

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
* `?access_token=ACCESS_TOKEN`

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
* `?access_token=ACCESS_TOKEN`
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
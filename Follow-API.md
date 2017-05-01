---

## Get follows of user
Get the list of users of {id} user follows.

### `GET /users/{id}/follows`

#### Header
* `Accept`: `"application/json"`

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json;charset=UTF-8"`

#### Body
```json
{
  "follower": [
    1,
    3
  ],
  "following": [
    2,
    3
  ]
}
```

---

## create follows of user

### `POST /users/{id}/follows`

#### Header
* `Accept`: `"application/json"`

### Response
* `Status: 200`

#### Header
* `Content-Type: "application/json;charset=UTF-8"`
* `Accept: "application/json"`

#### Body
```json
{
  "follower": [],
  "following": [
    2
  ]
}
```

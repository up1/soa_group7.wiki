## Get reactions
Get reactions of post

### `GET /posts/{post_id}/reacts`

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
    "reactions": [
        {
            "id": 1,
            "type": "like",
            "user": {
                "id": 66,
                "profile_picture": "path/to/picture",
                "display_name": "jack"
            }
        }
    ]
}
```

---

## Make reaction
React to post

### `POST /posts/{post_id}/reacts`

#### Header
* `Content-Type`: `"application/json"`

#### Query Parameters
* `?access_token=ACCESS_TOKEN`

#### Body
```json
{
    "type": "haha"
}
```

### Response
* `Status: 201`

---

## Update reaction (Change reaction)
Update react on post

### `PUT /posts/{post_id}/reacts/{reaction_id}`

#### Header
* `Content-Type`: `"application/json"`

#### Query Parameters
* `?access_token=ACCESS_TOKEN`

#### Body
```json
{
    "type": "haha"
}
```

### Response
* `Status: 200`

---

## Remove reaction
Remove Reaction on post.

### `DELETE /posts/{post_id}/reacts/{reaction_id}`

#### Query Parameters
* `?access_token=ACCESS_TOKEN`

### Response
* `Status: 200`

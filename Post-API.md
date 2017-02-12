# Post API

## `GET posts`

View post feed.
* `Content-Type`: `"application/json"`
* `Accept`: `"application/json"`
* `?access_token=ACCESS_TOKEN`
```json
{"limit": 20}
```

===
### Example response
* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
```json
{
  "data":[
    {
      "id":1,
      "type":"image",
      "comments":4,
      "caption":"",
      "reactions":2,
      "created_time":"1279340983",
      "image":{
        "url":"",
        "width":612,
        "height":612
      },
      "user":{
        "id":2,
        "full_name":"aaa bbb",
        "profile_picture":"",
        "display_name":"aaa"
      }
    },
    {
      "id":2,
      "type":"video",
      "comments":0,
      "caption":"",
      "reactions":3,
      "created_time":"1279340683",
      "image":{
        "url":"",
        "width":612,
        "height":612
      },
      "video":{
        "url":"",
        "width":612,
        "height":612
      },
      "user":{
        "id":2,
        "full_name":"aaa bbb",
        "profile_picture":"",
        "display_name":"aaa"
      }
    }
  ]
}
```


## `POST posts`

Create new post
* `Content-Type`: `"application/json"`
* `?access_token=ACCESS_TOKEN`
```json
{
    "type": "image",
    "caption": "",
    "created_time": "1279340983",
    "image": ""
}
```

===
### Example response
* `Status: 200`

## `GET posts/{id}`

View post.
* `Accept`: `"application/json"`
* `?access_token=ACCESS_TOKEN`

===
### Example response
* `Status: 200`
* `Content-Type: "application/json;charset=UTF-8"`
```json
{
  "data":{
    "id":1,
    "type":"image",
    "comments":4,
    "caption":"",
    "reactions":2,
    "created_time":"1279340983",
    "image":{
      "url":"",
      "width":612,
      "height":612
    },
    "user":{
      "id":2,
      "full_name":"aaa bbb",
      "profile_picture":"",
      "display_name":"aaa"
    }
  }
}
```

## `PUT posts/{id}`

Update post caption.
* `Content-Type`: `"application/json"`
* `?access_token=ACCESS_TOKEN`
```json
{
    "caption": "",
    "updated_time": "1279340983"
}
```
===
### Example response
* `Status: 200`

## `DELETE posts/{id}`

Delete post.
* `?access_token=ACCESS_TOKEN`

===
### Example response
* `Status: 200`
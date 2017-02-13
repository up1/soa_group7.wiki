### User(full)

```javascript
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

### User(minimal)

```javascript
{
    "id": 1,
    "profile_picture": "path/to/picture",
    "display_name": "mynickname"
}
```

### Image

```javascript
{
    "url":"path/to/picture",
    "width":612,
    "height":612
}
```

### Video

```javascript
{
    "url": "path/to/video",
    "length": 12345678, // milliseconds 
    "width":612,
    "height":612,
    "thumbnail": Image
}
```



### Post (image)

```javascript
{
    "id": 1,
    "type": "image",
    "comments": 4,
    "caption": "Post caption",
    "reactions": 2,
    "created_time": 1279340983, // milliseconds
    "image": Image,
    "user": User (minimal)
}
```

### Post (video)

```javascript
{
    "id": 2,
    "type": "video",
    "comments": 0,
    "caption": "Post caption",
    "reactions": 3,
    "created_time": 1279340683, // milliseconds
    "video": Video,
    "user": User (minimal)
}
```

### Comment

```javascript
{
    "id": 420,
    "created_time": 1280780324, // milliseconds
    "text": "Really amazing photo!",
    "from": User (minimal),
}
```

### Reaction

```javascript
{
    "id": 1,
    "type": "like",
    "from": User (minimal)
}
```

### Notification

```javascript
{
    "id": 420,
    "type": "comment" || "reaction" || "followed_by",
    "text": "Jack like your photo",
    "thumbnail": Image,
    "from": User (minimal) || { "post_id": 1, "comment_id": 1 || "reaction_id": 1 }
}
```
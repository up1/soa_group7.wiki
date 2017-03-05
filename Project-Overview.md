#Shenzhentagram
Shenzhentagram is an Instagram-like application that you can share your photos or videos. Follow your friends to see their moment, and interact with other people around the universe!

##Feature
- Post Picture or Video
- Comment and Make reaction on post
- Follow other Users
- Login and Register with email and password
- Search and View profile
- Receive notification when get like or comment

##Service Architecture
[[images/Project-Overview/services_architecture_diagram.png]]
- Authentication
    - Generate JWT Token for accessing the services (Login)
- User
    - Register new User
    - Get user information
    - find user
- Follower
    - Manage user follow and follower
    - Follow to user (subscribe)
- Image
    - Manage image storage
    - Access/Upload/Remove
- Video
    - Manage video storage
    - Access/Upload/Remove
- Post
    - Manage user posts
    - Get user posts
    - Post a new image or video with message
- Comment
    - Comment to post
- Reaction
    - Make a reaction on post
- Notification
    - Manage user notify message (unread/read)

##UI
### Prototype
[[images/Project-Overview/prototype1.png]][[images/Project-Overview/prototype2.png]][[images/Project-Overview/prototype3.png]]

###Mockup
[Link](http://drive.protoshare.com/?state=%7B"ids":%5B"0Bxz3_lgZp24RaDRSRWhzSzFuREU"%5D,"action":"open"%7D)

UI based on [Instagram](https://www.instagram.com/)

[[images/Project-Overview/instagram1.png]]

[[images/Project-Overview/instagram2.png]] 


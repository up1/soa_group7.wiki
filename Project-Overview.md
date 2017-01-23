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
    - Register new User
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
[[images/Project-Overview/prototype1.png]][[images/Project-Overview/prototype2.png]]
### Mockup
[[http://dg117jbyarqyn.cloudfront.net/sb-9.4/7494/view.html?close=&hostOrigin=http%3A%2F%2Fdrive.protoshare.com&hostSource=opener]]

design based on [https://www.instagram.com/](Instagram)

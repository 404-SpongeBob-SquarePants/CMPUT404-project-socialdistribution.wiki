## **Post**

#### 1. As anyone, view a author's timeline posts: ``/api/user/{USERNAME}/user_posts/  GET`` 

Request format: Body not required. Authorization optional.

Response status code and body format:
```
200 OK
[
    {
        "id": "501ab617-f97f-4ab7-8c73-a4686710b7db",
        "author": {
            "username": "user1",
            "email": "user1@email.com",
            "displayName": "Jackie Chans",
            "host": "http://127.0.0.1:3000/",
            "github": "https://github.com/user2",
            "bio": "I am a user1",
            "url": "http://127.0.0.1:3000/author/user1"
        },
        "source": "http://127.0.0.1:3000/",
        "origin": "http://127.0.0.1:3000/",
        "title": "post1",
        "description": "",
        "content": "this is post1 by user 1",
        "contentType": "text/markdown",
        "isImage": false,
        "images": "",
        "categories": "",
        "published": "2020-03-07T14:02:07.801178-07:00",
        "updated": "2020-03-07T14:02:07.801211-07:00",
        "visibility": "PUBLIC",
        "visibleTo": "",
        "unlisted": false
    },
    {
        "id": "9636acbc-4abd-4db9-9046-72b01870f9ca",
        "author": {
            "username": "user1",
            "email": "user1@email.com",
            "displayName": "Jackie Chans",
            "host": "http://127.0.0.1:3000/",
            "github": "https://github.com/user2",
            "bio": "I am a user1",
            "url": "http://127.0.0.1:3000/author/user1"
        },
        "source": "http://127.0.0.1:3000/",
        "origin": "http://127.0.0.1:3000/",
        "title": "post2",
        "description": "des2",
        "content": "This post2 by user2",
        "contentType": "text/plain",
        "isImage": false,
        "images": "",
        "categories": "",
        "published": "2020-03-07T14:08:52.725187-07:00",
        "updated": "2020-03-07T19:04:08.973146-07:00",
        "visibility": "FOAF",
        "visibleTo": "",
        "unlisted": false
    }
]
```
```
401 Unauthorized
{
    "detail": "Invalid token."
}
```
#### 2. As anyone, view all posts that are visible to me: ``/api/post/ GET`` 
Request format: Body not required. Authorization optional.

Response status code and body format:
```
200 OK
Same as 1. responses.
```
#### 3. As anyone, view a specific post: ``/api/post/{POST_ID}/  GET`` 

Request format: Body not required. Authorization optional.

Response status code and body format:
```
200 OK
{
    "id": "501ab617-f97f-4ab7-8c73-a4686710b7db",
    "source": "http://127.0.0.1:3000/",
    "origin": "http://127.0.0.1:3000/",
    "title": "post1",
    "description": "",
    "content": "this is post1 by user 1",
    "contentType": "text/markdown",
    "isImage": false,
    "images": "",
    "categories": "",
    "published": "2020-03-07T14:02:07.801178-07:00",
    "updated": "2020-03-07T14:02:07.801211-07:00",
    "visibility": "PUBLIC",
    "visibleTo": "",
    "unlisted": false,
    "author": "user1"
}
```
```
404 Not Found
{
    "detail": "Not found."
}
```
#### 4. As an author, post a post: ``/api/post/  POST``
Request format: Authorization required.

```
{	
	"title": "post4",
	"description": "des4",            //optional, default: ""
	"content": "This post4 by user3",  
	"contentType": "text/plain",      //optional, default: text/markdown
	"isImage": false,                 //optional, default: false
	"visibility": "PUBLIC",           //optional, default: public
	"visibleTo": "",                  //optional, default: null
	"unlisted": false                 //optional, default: false
}
```
Note: 

If **isImage** is **false**: contentType is chosen from {"text/plain", "text/markdown"}

If **isImage** is **true**: contentType is chosen from {"image/png;base64", "image/jpeg;base64"}.

Response status code and body format:

```
201 Created
{
    "id": "6ebf542e-37ab-4a2c-9672-a25df0964041",
    "source": "http://127.0.0.1:3000/",
    "origin": "http://127.0.0.1:3000/",
    "title": "post4",
    "description": "des4",
    "content": "This post4 by user3",
    "contentType": "text/plain",
    "isImage": false,
    "images": null,
    "categories": null,
    "published": "2020-02-27T16:04:52.925429-07:00",
    "visibility": "PUBLIC",
    "visibleTo": null,
    "unlisted": false,
    "author": 7
}
```
```
400 Bad Request
{
    "title": [
        "This field is required."
    ]
}
```

#### 5. As an author, update a post: ``/api/post/{POSTID}/  PATCH``
Request format: Authorization required.
```
{
    "description": "des5"
}
```

Response status code and body format:
```
200 OK
{
    "id": "86b21c27-dc5a-481b-bf4c-dc684c6cff87",
    "source": "http://127.0.0.1:3000/",
    "origin": "http://127.0.0.1:3000/",
    "title": "post4",
    "description": "des5",
    "content": "This post4 by user3",
    "contentType": "text/plain",
    "isImage": false,
    "images": "",
    "categories": "",
    "published": "2020-02-27T15:12:39.212871-07:00",
    "visibility": "PUBLIC",
    "visibleTo": "",
    "unlisted": false,
    "author": 7
}
```

Response status code and body format:
#### 6. As an author, delete a post: ``/api/post/{POSTID}/  DELETE``
Request format:  Body not required. Authorization required.

Response status code and body format:
```
204 No Content
```
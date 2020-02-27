## **Post**

#### 1. As an author, view my own posts: ``/api/post/myPosts/  GET`` 

Request format: Body not required. Authorization required.

Response status code and body format:
```
200 OK
[
    {
        "id": "e7fe71f0-b0ed-42ea-a938-2d36b2174688",
        "source": "http://127.0.0.1:3000/",
        "origin": "http://127.0.0.1:3000/",
        "title": "post2",
        "description": "des2",
        "content": "This post 2 by user 2",
        "contentType": "text/plain",
        "isImage": false,
        "images": "",
        "categories": "study",
        "published": "2020-02-27T15:10:30.635725-07:00",
        "visibility": "PUBLIC",
        "visibleTo": "",
        "unlisted": false,
        "author": 3
    },
    {
        "id": "4818b521-db61-4149-9aaa-e87ed4f06a35",
        "source": "http://127.0.0.1:3000/",
        "origin": "http://127.0.0.1:3000/",
        "title": "post4",
        "description": "des4",
        "content": "This post4 by user3",
        "contentType": "text/plain",
        "isImage": false,
        "images": null,
        "categories": null,
        "published": "2020-02-27T15:51:09.268737-07:00",
        "visibility": "PUBLIC",
        "visibleTo": "",
        "unlisted": false,
        "author": 7
    }
]
```
```
401 Unauthorized
{
    "detail": "Authentication credentials were not provided."
}
```
#### 2. As an author, view a specific post of mine: ``/api/post/myPosts/{POSTID}/  GET`` 

Request format: Body not required. Authorization required.

Response status code and body format:
```
200 OK
{
    "id": "4818b521-db61-4149-9aaa-e87ed4f06a35",
    "source": "http://127.0.0.1:3000/",
    "origin": "http://127.0.0.1:3000/",
    "title": "post4",
    "description": "des4",
    "content": "This post4 by user3",
    "contentType": "text/plain",
    "isImage": false,
    "images": null,
    "categories": null,
    "published": "2020-02-27T15:51:09.268737-07:00",
    "visibility": "PUBLIC",
    "visibleTo": "",
    "unlisted": false,
    "author": 7
}
```
```
404 Not Found
{
    "detail": "Not found."
}
```
#### 3. As anyone, view all posts that are visible to me: ``/api/post/visiblePosts/  GET`` 
Request format: Body not required. Authorization optional.

Response status code and body format:
```
200 OK
Same as 1. responses.
```
#### 4. As anyone, view a specific post that is visible to me: ``/api/post/visiblePosts/{POSTID}/  GET`` 
Request format: Body not required. Authorization optional.

Response status code and body format:
```
200 OK
Same as 2. response.
```

```
404 Not Found
{
    "detail": "Not found."
}
```
#### 5. As an author, post a post: ``/api/post/myPosts/  POST`` or ``/api/post/visiblePosts/ POST``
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

#### 6. As an author, update a post: ``/api/post/myPosts/{POSTID}/  PATCH`` or ``/api/post/visiblePosts/{POSTID}/ PATCH``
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
#### 7. As an author, delete a post: ``/api/post/myPosts/{POSTID}/  DELETE`` or ``/api/post/visiblePosts/{POSTID}/ DELETE``
Request format:  Body not required. Authorization required.

Response status code and body format:
```
204 No Content
```
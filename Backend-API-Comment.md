## **Post**

#### 1. As a author, post a comment: ``/api/post/{POST_ID}/post_comment/  POST`` 

Request format: Body required. Authorization required.
```
{
    "content": "this is comment 1 for post 1 by user 3",
    "contentType": "text/markdown"                         //optinal, default: "text/markdown"
}
```
Response status code and body format:
```
201 Created
{
    "id": "af19a7a6-3d78-47cf-aff6-2118a4de7857",
    "post": "ef281d7e-1df7-46b7-b112-595f0e97167b",
    "content": "this is comment 1 for post 1 by user 3",
    "contentType": "text/markdown",
    "published": "2020-03-07T21:17:05.938526-07:00",
    "updated": "2020-03-07T21:17:05.938576-07:00",
    "author": "user3"
}
```
```
401 Unauthorized
{
    "detail": "Invalid token."
}
```
#### 2. As anyone, view all comments of a post: ``/api/post/{POST_ID}/get_comments/ GET`` 
Request format: Body not required. Authorization optional.

Response status code and body format:
```
200 OK
[
    {
        "id": "af19a7a6-3d78-47cf-aff6-2118a4de7857",
        "post": "ef281d7e-1df7-46b7-b112-595f0e97167b",
        "content": "this is comment 1 for post 1 by user 3",
        "contentType": "text/markdown",
        "published": "2020-03-07T21:17:05.938526-07:00",
        "updated": "2020-03-07T21:17:05.938576-07:00",
        "author": "user3"
    },
    {
        "id": "d42d29a1-a52e-4fd2-9278-e5cc8de04a2c",
        "post": "ef281d7e-1df7-46b7-b112-595f0e97167b",
        "content": "this is comment 2 for post 1 by user 3",
        "contentType": "text/markdown",
        "published": "2020-03-07T21:22:49.027057-07:00",
        "updated": "2020-03-07T21:22:49.027096-07:00",
        "author": "user3"
    }
]
```
#### 3. As anyone, update a specific comment: ``/api/comment/{COMMENT_ID}/  PATCH`` 

Request format: Body required. Authorization required.
```
{	
	"content":"this is comment 2 for post 1 by user 3 updated" 
}
```
Response status code and body format:
```
200 OK
{
    "id": "af19a7a6-3d78-47cf-aff6-2118a4de7857",
    "post": "ef281d7e-1df7-46b7-b112-595f0e97167b",
    "content": "this is comment 2 for post 1 by user 3 updated",
    "contentType": "text/markdown",
    "published": "2020-03-07T21:17:05.938526-07:00",
    "updated": "2020-03-07T21:26:29.167421-07:00",
    "author": "user3"
}
```
```
404 Not Found
{
    "detail": "Not found."
}
```
#### 4. As an author, delete a comment: ``/api/comment/{COMMENT_ID}/  DELETE``
Request format: Body not required. Authorization required.

Response status code and body format:

```
204 No Content
```
```
400 Not Found
{
    "detail": "Not found."
}
```
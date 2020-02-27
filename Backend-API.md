**Default Headers in HTTP requests**
```
Authorization: "Token {706ffb1b305d4-----ATOKEN---5e34d99ec}"  // if (Authorization) specified below
Content-type:"application/json"
Host: {HOST}
Content-Length: {ANINTEGER}
Connection: keep-alive
```
***

## **Author and Admin**

#### 1. As an author, signup: ``/api/user/signup/  POST`` 
Request format:
```
{
	"username":"user2",
	"email":"user2@gmail.com",
	"password1":"passqwer",
	"password2":"passqwer"
}
```
Response status code and body format:
```
201 Created
{
    "key": "cf0fef90f1ad4572e313df0fda01f00ca77be14f"
}
```
```
400 Bad Request
{
    "non_field_errors": [
        "The two password fields didn't match."
    ]
}
```
```
400 Bad Request
{
    "username": [
        "A user with that username already exists."
    ]
}
```
```
400 Bad Request
{
    "email": [
        "A user is already registered with this e-mail address."
    ]
}
```
```
400 Bad Request
{
    "password1": [
        "This password is too short. It must contain at least 8 characters.",
        "This password is too common."
    ]
}
```
#### 2. As an admin or author, login: ``/api/user/login/  POST`` 
Request format:
```
{
    "email":"user1@email.com",
    "password":"passqwer"
}
```
Response status code and body format:
```
200 OK
{
    "key": "cf0fef90f1ad4572e313df0fda01f00ca77be14f"
}
```
```
400 Bad request
{
    "non_field_errors": [
        "The email and the password is not matched."
    ]
}
```
```
400 Bad request
{
    "non_field_errors": [
        "This email has not registered yet."
    ]
}
```
#### 3. As anyone (even anonymous), view all authors' profiles: ``/api/user/author/  GET``
Request format: Body not required.

Response status code and body format:
```
200 OK
[
    {
        "username": "user1",
        "email": "user1@email.com",
        "first_name": "",
        "last_name": "",
        "host": "http://127.0.0.1:3000/",
        "github": null,
        "bio": null,
        "url": "http://127.0.0.1:3000/author/user1"
    },
    {
        "username": "user2",
        "email": "user2@gmail.com",
        "first_name": "",
        "last_name": "",
        "host": "http://127.0.0.1:3000/",
        "github": null,
        "bio": null,
        "url": "http://127.0.0.1:3000/author/user2"
    }
]
```
#### 4. As anyone (even anonymous), view an author's profile: ``/api/user/author/{USERNAME}/  GET``
Request format: Body not required.

Response status code and body format:
```
200 OK
{
    "username": "user1",
    "email": "user1@email.com",
    "first_name": "",
    "last_name": "",
    "host": "http://127.0.0.1:3000/",
    "github": null,
    "bio": null,
    "url": "http://127.0.0.1:3000/author/user1"
}
```
#### 5. Update an author's profile as its owner or admin: ``/api/user/author/{USERNAME}/  PUT or PATCH``
Request format: Authorization required
```
{
    "username": "user2",
    "email": "user2@email.com",
    "first_name": "",
    "last_name": "",
    "host": "http://127.0.0.1:3000/",
    "github": "https://github.com/user2",
    "displayName": "Jackie Chan",
    "bio": "I am a student"
}
```
Response status code and body format:
```
200 OK
{
    "username": "user2",
    "email": "user2@email.com",
    "first_name": "",
    "last_name": "",
    "host": "http://127.0.0.1:3000/",
    "github": "http://github.com/user2",
    "bio": "I am a student",
    "url": "http://127.0.0.1:3000/author/user2"
}
```
```
401 Unauthorized
{
    "detail": "Authentication credentials were not provided."
}
```
```
403 Forbidden
{
    "detail": "You must be the owner of the object."
}
```
```
400 Bad Request
{
    "github": [
        "Enter a valid URL."
    ]
}
```
```
400 Bad Request
{
    "username": [
        "A user with that username already exists."
    ],
    "email": [
        "User with this email already exists."
    ]
}
```

#### 6. Delete an author's profile as its owner or admin: ``/api/user/author/{USERNAME}/  DELETE``
Request format: Authorization required. Body not required.

Response status code and body format:
```
204 No Content
```
```
401 Unauthorized
{
    "detail": "Authentication credentials were not provided."
}
```
```
401 Unauthorized
{
    "detail": "Invalid token."
}
```
```
403 Forbidden
{
    "detail": "You must be the owner of the object."
}
```
***

## **Post**

#### 1. As an author, view my own posts and its comments: ``/api/post/myPosts/  GET`` 
Request format: 

Response status code and body format:

#### 2. As an author, view a specific post of mine and its comments: ``/api/post/myPosts/{POSTID}/  GET`` 
Request format: 

Response status code and body format:
#### 3. As an author, view all posts that are visible to me and their comments: ``/api/post/visiblePosts/  GET`` 
Request format: 

Response status code and body format:
#### 4. As an author, view a specific post that is visible to me and their comments: ``/api/post/visiblePosts/{POSTID}/  GET`` 
Request format: 

Response status code and body format:
#### 5. As an author, post a post: ``/api/post/myPosts/  POST`` or ``/api/post/visiblePosts/ POST``
Request format: 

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

#### 6. As an author, update a post: ``/api/post/myPosts/{POSTID}/  POST`` or ``/api/post/visiblePosts/{POSTID}/ POST``
Request format: 

Response status code and body format:
#### 7. As an author, partially update a post: ``/api/post/myPosts/{POSTID}/  PATCH`` or ``/api/post/visiblePosts/{POSTID}/ PATCH``
Request format: 

Response status code and body format:
#### 8. As an author, delete a post: ``/api/post/myPosts/{POSTID}/  DELETE`` or ``/api/post/visiblePosts/{POSTID}/ DELETE``
Request format: 

Response status code and body format:
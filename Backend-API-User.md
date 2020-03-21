**Default Headers in HTTP requests**
```
"Authorization" : "Token {706ffb1b305d4-----ATOKEN---5e34d99ec}"  // if (Authorization) specified below
"Content-type" : "application/json"
```
***

## **Author and Admin**
#### 0. Get current logged-in user profile: ``/author/current_user/  GET`` 
Request format: Body not required. Authorization required.

Response status code and body format:
```
200
{
    "id": "https://spongebook.herokuapp.com/author/41f7b891-e535-44ef-a795-b15f1dbab035",
    "host": "https://spongebook.herokuapp.com/",
    "displayName": "user1",
    "url": "https://spongebook.herokuapp.com/author/41f7b891-e535-44ef-a795-b15f1dbab035",
    "friends": [],
    "github": null,
    "email": "user1@email.com",
    "bio": null
}
```
```
401 Unauthorized //when token not provided.
```
#### 1. As an admin or author, signup: ``/signup/  POST`` 
Request format:
```
{
    "username":"user2",
    "email": "user2@email.com",
    "password1": "passqwer",
    "password2": "passqwer"
}
```
Response status code and body format:
```
201 Created
{
    "key": "cf0fef90f1ad4572e313df0fda01f00ca77be14f"
}
```
#### 2. As an author, login: ``/api/user/login/  POST`` 
Request format:
```
{
	"email":"user2@gmail.com",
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
400 Bad Request
{
    "non_field_errors": [
        "Please wait for the approval of administrator"
    ]
}
```
```
400 Bad Request
{
    "non_field_errors": [
        "This email has not registered yet."
    ]
}
```
```
400 Bad Request
{
    "username": [
        "The email and the password are not matched."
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
#### 5. Update an author's profile as its owner or admin: ``/api/user/author/{USERNAME}/  PATCH``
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
#### 7. Get a list of usernames : ``/api/user/author/username_list/  GET`` 
Request format: Body not required. Authorization required.

Response status code and body format:
```
200
{
    "usernames": [
        "user1",
        "user2",
        "user3"
    ]
}
```
## Login the author
front end: http://127.0.0.1:3000/login/

back end api: http://127.0.0.1:8000/api/login/

**request format**
```json
POST /api/login/ HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
    "email":"user4@email.com",
    "password":"passqwer"
}
```
**login successfully response format**
```json
{
    "key": "cf0fef90f1ad4572e313df0fda01f00ca77be14f"
}
```
> This key will be used as part of the header to send GET request further**

**author not approved yet response format**
```json
{
    "non_field_errors": [
        "Unable to log in with provided credentials."
    ]
}
```

**email and password not match response format**
```json
{
    "non_field_errors": [
        "Unable to log in with provided credentials."
    ]
}
```

**author not existed response format**
```json
{
    "non_field_errors": [
        "Unable to log in with provided credentials."
    ]
}
```
## Sign up the new author
front end: http://127.0.0.1:3000/signup/

**request format**
```json
POST /api/signup/ HTTP/1.1
Host: localhost:8000
Content-Type: application/json

{
    "username":"user6",
    "email":"user6@email.com",
    "password1":"passqwer",
    "password2":"passqwer"
}
```
back end api: http://127.0.0.1:8000/api/signup/

**response format**
```json
{
    "key": "6e6d760892fdf5d8f0d817f302d86e47d93f7559"
}
```
## Log out the current user
front end: http://127.0.0.1:3000/logout/

**request format**
```json
POST /api/logout/ HTTP/1.1
Host: localhost:8000
Content-Type: application/json

```
back end api: http://127.0.0.1:8000/api/logout/

**response format**
```json
{
    "detail": "Successfully logged out."
}
```
## Update current user's profile
front end: http://127.0.0.1:3000/author/user4/

back end api: http://localhost:8000/api/author/user4/

**request format**
```json
PUT /api/author/user4/ HTTP/1.1
Host: localhost:8000
Authorization: Token cf0fef90f1ad4572e313df0fda01f00ca77be14f
Content-Type: application/json

{
    "username":"user4",
    "email":"user4@email.com",
    "first_name":"Yuan"
}
```

**response format**
```json
{
    "username": "user4",
    "email": "user4@email.com",
    "first_name": "Yuan",
    "last_name": "",
    "host": "http://127.0.0.1:3000/",
    "github": null,
    "bio": null,
    "url": "http://127.0.0.1:3000/author/user4"
}
```

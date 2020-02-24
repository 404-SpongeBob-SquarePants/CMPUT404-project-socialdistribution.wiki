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
**response format**
```json
{
    "key": "cf0fef90f1ad4572e313df0fda01f00ca77be14f"
}
```
**This key will be used as part of the header to send GET request further**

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


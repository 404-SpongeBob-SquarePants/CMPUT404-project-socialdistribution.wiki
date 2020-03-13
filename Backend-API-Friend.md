**Default Headers in HTTP requests**
```
"Authorization" : "Token {706ffb1b305d4-----ATOKEN---5e34d99ec}"  // if (Authorization) specified below
"Content-type" : "application/json"
```
***

#### 1. As an author, get my friend requests: ``/api/friend/friend_request/  GET`` 
Response status code and body format:
```
200 OK
[
    {
        "id": "0f00f20d-3e13-46bd-abd3-4b1ca7842629",
        "date": "2020-03-07",
        "status": "U",
        "f1Id": "user1",
        "f2Id": "user2"
    },
    {
        "id": "566ecfe7-ca49-4a90-abd0-446ea98f17a6",
        "date": "2020-03-07",
        "status": "U",
        "f1Id": "user1",
        "f2Id": "user3"
    },
    {
        "id": "5df37104-cd60-4e7d-adb5-9e396fa8632e",
        "date": "2020-03-07",
        "status": "U",
        "f1Id": "user1",
        "f2Id": "user4"
    }
]
```

#### 2. As an author, get my friends: ``/api/friend/my_friends/  GET`` 
Response status code and body format:
```
200 OK
[
    {
        "id": "566ecfe7-ca49-4a90-abd0-446ea98f17a6",
        "date": "2020-03-07",
        "status": "A",
        "f1Id": "user1",
        "f2Id": "user3"
    },
    {
        "id": "5df37104-cd60-4e7d-adb5-9e396fa8632e",
        "date": "2020-03-07",
        "status": "A",
        "f1Id": "user1",
        "f2Id": "user4"
    },
    {
        "id": "accc001e-981a-484c-abc8-5e879be77f73",
        "date": "2020-03-07",
        "status": "A",
        "f1Id": "user6",
        "f2Id": "user1"
    }
]
```

#### 3. As an author, add a friend request: ``/api/friend/friend_request/  POST`` 
Request format:
```
{
    "f2Id":"user5"
}
```
Response status code and body format:
```
201 Created
{
    "id": "13f243ed-eb0d-4233-96e8-e25774ea32e5",
    "date": "2020-03-07",
    "status": "U",
    "f1Id": "user1",
    "f2Id": "user5"
}
```

#### 4. As an author, accept friend request: ``/api/friend/friend_request/{friend_request_id}  PATCH`` 
Request format:
```
{
    "f1Id":"user1",
    "status","A"
}
```
Response status code and body format:
```
200 OK
{
    "id": "13f243ed-eb0d-4233-96e8-e25774ea32e5",
    "date": "2020-03-07",
    "status": "A",
    "f1Id": "user1",
    "f2Id": "user5"
}
```

#### 5. As an author, remove my friend: ``/api/friend/my_friends/{friend_id}  PATCH`` 
Request format:
```
{
    "f1Id","user1",
    "status","R"
}
```
Response status code and body format:
```
204 No Content
{
}
```

#### 6. As an author, reject friend request: ``/api/friend/friend_request/{friend_request_id}  PATCH`` 
Request format:
```
{
    "f1Id":"user1",
    "status","R"
}
```
Response status code and body format:
```
204 No Content
{
}
```

#### 7. As an author, I want to know if I am friend with another author: ``/api/friend/if_friend/{username}  GET``
Response status code and body format:
```
200 OK
{
    "status":"friend"
}
```
```
200 OK
{
    "status":"unfriend"
}
```
```
200 OK
{
    "status":"pending"
}
```


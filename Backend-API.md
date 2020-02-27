## **Author and Admin**

#### As an author, signup: `/api/user/signup/  POST` 

#### As an admin or author, login: `/api/user/login/  POST` 

#### As an admin or author, view all authors' profiles: `/api/user/author/  GET`

#### As an admin or author, view an author's profile: `/api/user/author/{USERNAME}/  GET`

#### Update an author's profile as its owner or admin: `/api/user/author/{USERNAME}/  PUT`

#### Partially Update an author's profile as its owner or admin: `/api/user/author/{USERNAME}/  PATCH`

#### Delete an author's profile as its owner or admin: `/api/user/author/{USERNAME}/  DELETE`

***

## **Post**

#### As an author, view my own posts and its comments: `/api/post/myPosts/  GET` 

#### As an author, view a specific post of mine and its comments: `/api/post/myPosts/{POSTID}/  GET` 

#### As an author, view all posts that are visible to me and their comments: `/api/post/visiblePosts/  GET` 

#### As an author, view a specific post that is visible to me and their comments: `/api/post/visiblePosts/{POSTID}/  GET` 

#### As an author, post a post: `/api/post/myPosts/  POST` or `/api/post/visiblePosts/ POST`

#### As an author, update a post: `/api/post/myPosts/{POSTID}/  POST` or `/api/post/visiblePosts/{POSTID}/ POST`

#### As an author, partially update a post: `/api/post/myPosts/{POSTID}/  PATCH` or `/api/post/visiblePosts/{POSTID}/ PATCH`

#### As an author, delete a post: `/api/post/myPosts/{POSTID}/  DELETE` or `/api/post/visiblePosts/{POSTID}/ DELETE`

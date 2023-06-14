# Backend Routes 

## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

`users`
* `GET /api/users/:id` - Returns the current user's information 
* `POST /api/users` - sign up for Mumblr to access user features
* `DELETE /api/users` - Delete account 

`session`
* `GET /api/session` - Maintain session
* `POST /api/session` - Log in 
* `DELETE /api/session` - Log out

`Follows`
* `POST /api/follows` - Creates a new follow 
* `DELETE /api/follows` - Deletes a follow 

`Likes`
* `POST /api/likes` - Creates a new like
* `DELETE /api/likes` - Deletes a like 

`Posts`
* `GET /api/posts` - Returns posts index
* `GET /api/posts/:id` - Returns post
* `POST /api/posts` - Creates a new post
* `PATCH /api/posts/:id` - Edit an existing post
* `DELETE /api/posts/:id` - Delete an existing post

`Reblogs`
* `GET /api/reblogs` - Returns reblogged posts index
* `GET /api/reblogs/:id` - Returns reblogged post
* `POST /api/reblogs` - Creates a new reblogged post
* `DELETE /api/reblogs/:id` - Delete an existing reblogged post

`Comments`
* `POST /api/comments` - Creates a new comment
* `DELETE /api/comments` - Deletes an existing comment






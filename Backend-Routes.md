## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users` - returns all users for User Search feature
* `GET /api/users/:id` - returns user info for Profile Page View
* `POST /api/users` - sign up

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `friends`

* `POST /api/friends` - submit a friend request
* `PATCH /api/friends/:id` - approve a friend request
* `DELETE /api/friends/:id` - deny or cancel a friend request

### `posts`

* `GET /api/posts` - return all posts limited by friends relation
* `GET /api/users/:user_id/posts` - return all posts made by a user
* `GET /api/posts/:id` - return a post
* `POST /api/posts` - create a new post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post

### `comments`

* `GET /api/comments/:id` - return a comment
* `GET /api/posts/:post_id/comments` - return all comments on a post
* `POST /api/posts/:post_id/comments` - comment on a post
* `POST /api/comments/:comment_id/comments` - reply to a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - delete a comment

### `likes`

* `GET /api/posts/:post_id/likes` - return all likes for a post
* `GET /api/comments/:comment_id/likes` - return all likes for a comment
* `POST /api/comments` - like a post or a comment
* `DELETE /api/comments/:id` - remove a like

### `photos`

* `GET /api/photos/:id` - return a photo
* `GET /api/users/:user_id/photos` - return a user's photos
* `POST /api/photos` - add a photo
* `PATCH /api/photos/:id` - edit a photo
* `DELETE /api/photos/:id` - remove a photo

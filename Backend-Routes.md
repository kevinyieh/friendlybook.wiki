## HTML 
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - used for searching for other users
* `POST /api/users` - used for signing up

### `friends`
* `GET /api/friends` - used for retrieving all friends of current user
* `POST /api/friends` - used for making a friend request/ accepting a friend request

### `posts`
* `GET /api/posts` - returns relevant posts (based on friends)
* `GET /api/posts/:post_id` - show page for single post
* `POST /api/users` - used for making posts
* `PATCH /api/posts/:post_id` - edit a post
* `DELETE /api/posts/:post_id` - delete a post

### `comments`
* `GET /api/comments` - return all relevant comments
* `POST /api/comments` - create a comment
* `PATCH /api/comments` - edit a comment
* `DELETE /api/comments` - delete a comment

### `likes`
* `GET /api/likes` - return all relevant likes
* `POST /api/likes` - create a like
* `DELETE /api/likes` - delete a like

### `notifications`
* `GET /api/notifications` - return all relevant notifications
* `PATCH /api/notification` - Update notifications when they've been seen

# Backend Routes
## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/` - Retrieve user's info (and uploaded videos) retrieve anything else?
* `POST /api/users` - Sign up new user
### `session`
* `POST /api/session` - Login
* `DELETE /api/session` - Logout
### `videos`
* `GET /api/videos` - Retrieve full list of videos for Video Index (Home)
* `GET /api/videos/:video_id` - Retrieve specific video for Video Show page
* `POST /api/videos` - Upload and save video to database
* `DELETE /api/videos/:video_id` - Allow user to delete their own videos
* `PATCH /api/videos/:video_id` - Allow user to update their own videos
* `GET /api/videos/:video_id/comments` - Retrieve all comments for a particular video
* `GET /api/videos/:video_id/likes` - Retrieve likes for a video
### `comments`
* `POST /api/comments` - Create a comment
* `DELETE /api/comments/:comment_id` - Delete a comment
* `PATCH /api/comments/:comment_id` - Update a comment
### `likes`
* `POST /api/likes' - Create a like 
* `DELETE /api/likes` - Remove a like
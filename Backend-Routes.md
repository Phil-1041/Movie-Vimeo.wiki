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
* `GET /api/videos/:videoId` - Retrieve specific video for Video Show page
* `POST /api/videos` - Upload and save video to database
* `DELETE /api/videos/:videoId` - Allow user to delete their own videos
* `PATCH /api/videos/:videoId` - Allow user to update their own videos
* `GET /api/videos/:videoId/comments` - Retrieve all comments for a particular video
* `GET /api/videos/:videoId/likes` - Retrieve likes for a video
### `comments`
* `POST /api/comments` - Create a comment
* `DELETE /api/comments/:commentId` - Delete a comment
* `PATCH /api/comments/:commentId` - Update a comment
### `likes`
* `POST /api/likes' - Create a like 
* `DELETE /api/likes` - Remove a like
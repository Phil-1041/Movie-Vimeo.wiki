# Backend Routes
## HTML
* `GET / StaticPagesController#root`
* `SHOW / 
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
### `comments`
* `POST /api/comments` - Create a comment
* `DELETE /api/comments/:comment_id` - Delete a comment
* `PATCH /api/comments/:comment_id` - Update a comment
### `likes`
* `POST /api/likes' - Create a like 
* `DELETE /api/likes` - Remove a like

No `GET` routes for comments and likes because these routes render the api/video/show.json.jbuilder view. See [Sample State](https://github.com/Phil-1041/FSP/wiki/Sample-State).
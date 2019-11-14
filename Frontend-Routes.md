## Frontend Routes

### Components are organized as follows:
* `Root`
  * `App`
    * `Modal`
    * `SplashNav`/`AuthNav`
    * (Main Content)
    * `Footer`

### Routes (defined in App) will render the Main Content
* `/` `AuthRoute` 
  * `Splash`
* `/home` `ProtectedRoute`
  * `Home`
* `/videos`
  * `VideoIndex`
* `/videos/upload`
  * `VideoUploadForm`
* `/video/:videoId`
  * `VideoShow`
* `/linkedin`
  * `Redirect` to Linkedin Profile

`Modal` contains the user authentication forms and signup forms for the user

  
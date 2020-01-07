## HTML
* `GET /` `staticPagesController#root`
***

## API Endpoints
### `users`
  * `/api/users/:user_id` -- `GET` <- returns a user's profile
  * `/api/users/:user_id` -- `POST` <- form page to for user profile edit form
  * `/api/users/` -- `POST` <- creates a new user
***

### `session`
  * `/api/session` -- `POST` <- log in
  * `/api/session` -- `DELETE` <- log out
***

### `subCattits`
  * `/api/:sub_cattit_name/` -- `GET` <- returns a subCattit
  * `/api/:sub_cattit_name/edit` -- `GET` <- form page to for subCattit edit form
  * `/api/:sub_cattit_name/post` -- `GET` <- form page for subCattit post form
  * `/api/:sub_cattit_name/` -- `POST` <- posts to a subCattit
  * `/api/:sub_cattit_name/follow` -- `POST` <- subscribes to a subCattit
  * `/api/:sub_cattit_name/follow` -- `DELETE` <- subscribes to a subCattit
  * `/api/:sub_cattit_name/` -- `DELETE` <- deletes a subCattit

***

### `posts`
  * `/api/:sub_cattit_name/:postId` -- `GET` <- returns a post on a subCattit
  * `/api/:sub_cattit_name/:postId/edit` -- `GET` <- form page to for post edit form
  * `/api/:sub_cattit_name/post` -- `GET` <- form page for subCattit post form
  * `/api/:sub_cattit_name/` -- `POST` <- posts to a subCattit
  * `/api/:sub_cattit_name/:postId` -- `DELETE` <- deletes a post on a subCattit
***

### `comments`
  * `/api/:sub_cattit_name/:postId/comments` -- `GET` <- returns all comments for a post on a subCattit
  * `/api/:sub_cattit_name/:postId/comments/edit` -- `GET` <- form page for comment edit form
  * `/api/:sub_cattit_name/:postId/:commentId` -- `GET` <- returns comment and child comments on a post
  * `/api/:sub_cattit_name/:postId/` <- `POST` -- posts to comment to post on subCattit
  * `/api/:sub_cattit_name/:postId/:commentId` -- `DELETE` <- deletes a comment on a subCattit
***

### `user profiles`
  * `/api/u/:username` -- `GET` <- returns profile for a user (all user's posts)
  * `/api/u/:username/edit` -- `GET` <- edit user profile
  * `/api/u/:username/follow` -- `POST` <- follow a user's profile
  * `/api/u/:username/follow` -- `DELETE` <- follow a user's profile
***


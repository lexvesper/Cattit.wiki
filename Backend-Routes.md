## HTML
* `GET /` `staticPagesController#root`
***
#TODO MAKE SNAEK

## API Endpoints
### `users`
  * `/api/users/:userId` -- `GET` <- returns a user's profile
  * `/api/users/:userId/edit` -- `GET` <- form page to for user profile edit form
  * `/api/users/:userId` -- `POST` <- form page to for user profile edit form
  * `/api/users/` -- `POST` <- creates a new user
***

### `session`
  * `/api/session` -- `POST` <- log in
  * `/api/session` -- `DELETE` <- log out
***

### `subCattits`
  * `/api/:subCattitName/` -- `GET` <- returns a subCattit
  * `/api/:subCattitName/edit` -- `GET` <- form page to for subCattit edit form
  * `/api/:subCattitName/post` -- `GET` <- form page for subCattit post form
  * `/api/:subCattitName/` -- `POST` <- posts to a subCattit
  * `/api/:subCattitName/follow` -- `POST` <- subscribes to a subCattit
  * `/api/:subCattitName/follow` -- `DELETE` <- subscribes to a subCattit
  * `/api/:subCattitName/` -- `DELETE` <- deletes a subCattit

***

### `posts`
  * `/api/:subCattitName/:postId` -- `GET` <- returns a post on a subCattit
  * `/api/:subCattitName/:postId/edit` -- `GET` <- form page to for post edit form
  * `/api/:subCattitName/post` -- `GET` <- form page for subCattit post form
  * `/api/:subCattitName/` -- `POST` <- posts to a subCattit
  * `/api/:subCattitName/:postId` -- `DELETE` <- deletes a post on a subCattit
***

### `comments`
  * `/api/:subCattitName/:postId/comments` -- `GET` <- returns all comments for a post on a subCattit
  * `/api/:subCattitName/:postId/comments/edit` -- `GET` <- form page for comment edit form
  * `/api/:subCattitName/:postId/:commentId` -- `GET` <- returns comment and child comments on a post
  * `/api/:subCattitName/:postId/` <- `POST` -- posts to comment to post on subCattit
  * `/api/:subCattitName/:postId/:commentId` -- `DELETE` <- deletes a comment on a subCattit
***

### `user profiles`
  * `/api/u/:userName` -- `GET` <- returns profile for a user (all user's posts)
  * `/api/u/:userName/edit` -- `GET` <- edit user profile
  * `/api/u/:userName/follow` -- `POST` <- follow a user's profile
  * `/api/u/:userName/follow` -- `DELETE` <- follow a user's profile
***


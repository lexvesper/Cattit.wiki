## HTML
* `GET /` `staticPagesController#root`
***

## Api Endpoints
### `users`
  * `/api/users/:userId` <- `GET` <- returns a user's profile
  * `/api/users/:userId/edit` <- `GET` <- form page to for user profile edit form
  * `/api/users/:userId` <- `POST` <- form page to for user profile edit form
  * `/api/users/` <- `POST` <- creates a new user
***

### `session`
  * `/api/session` <- `POST` <- log in
  * `/api/session` <- `DELETE` <- log out
***

### `subCattit`
  * `/api/:subCattitName/` <- `GET` <- returns a subCattit
  * `/api/:subCattitName/edit` <- `GET` <- form page to for subCattit edit form
  * `/api/:subCattitName/post` <- `GET` <- form page to for user profile edit form
  * `/api/:subCattitName/` <- `POST` <- posts to a subCattit
  * `/api/:subCattitName/` <- `DELETE` <- deletes a subCattit
***

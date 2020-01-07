## Frontend Meowts 
##TODO replace subcattit id with name 

Components are organized as follows:

* `root` 
  *  `app`
    * `navbar`
    * `main component`
    * `sidebar`

The following routes, defined in App, will render components under `navbar` with `sidebar` to the right

`/`
  * `FeedComponent`

`/login`
  * `SessionForm`

`/signup`
  * `SessionForm`

`/c/:subCattitId`
 * `SubCattitComponent`

`c/users/:userId`
  * `ProfileComponent`

`c/:subCattitId/`
  * `SubCattitComponent`

`c/:subCattitId/create`
  * `PostForm`

`c/:subCattitName/:postId`
  * `SubcattitPostShow`

`c/:subCattitId/:postId/comment`
  * `SubcattitCommentForm`


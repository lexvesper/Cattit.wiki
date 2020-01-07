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

`/c/:subCattitName`
 * `SubCattitComponent`

`c/users/:userId`
  * `ProfileComponent`


`c/:subCattitName/create`
  * `PostForm`

`c/:subCattitName/:postId`
  * `SubcattitPostShow`

`c/:subCattitName/:postId/comment`
  * `SubcattitCommentForm`


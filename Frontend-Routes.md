## Frontend Meowts 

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

`/:subCattitName`
 * `SubCattitComponent`

`/users/:userId`
  * `ProfileComponent`


`/:subCattitName/create`
  * `PostForm`

`/:subCattitName/:postId`
  * `SubcattitPostShow`

`/:subCattitName/:postId/comment`
  * `SubcattitCommentForm`


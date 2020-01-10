## MVP List

### 1. Hosting on Heroku -- DONE!
Hosting on Heroku

### 2. User Authentication / Nav Bar & Dropdown -- DONE!
* User can log in and out and current user persists
* Modals for sign in/sign out. Modals link to each other.
* Log in and sign up errors display and clear 
* Dropdown component that will link to future components/routes
* Dropown component displays user greeting/username
* Out-of-scope features on Reddit top nav will be replaced by custom links

### 3. subCattits & Posts
* Subcattits have unique names that replace id.
* Custom routes ex: (/mew/:subCattitName)
* subCattits only display posts from that subCattit
* User can create and delete their own text posts
* Posts made on subCattit have associations to that subCattit
* Sidebar box for "subscribe" and subcattit description (same component)
* Separate page for create post form
* Post show page
* Infinite scroll

### 4. Feed
Separate component from posts component (fetches ALL posts). 

* Splash/landing page. 
* Separate controller from Posts controller
* Displays all posts on site (randomized for aesthetic) 
* Infinite scroll.
* Displays posts based on user follows/subscriptions when logged in (bonus)


### 5/6?. Upvotes, Downvotes, Follows and Subscriptions 
* Function: exactly as it says on the tin
* Subscriptions/follows allow customization of feed for users (bonus?) 
* Upvotes/Downvotes increment a single counter in the appropriate direction. 
* Subscriptions for subCattits 
* Subscriptions to user profile (bonus)

### 5/6?. Comments on Posts and Comment Chains 
May swap priorities with upvotes/etc. functionality, depending on what makes things look most "complete".
* Users are able to create, edit, and delete comments.
* Child comments should only belong to a single comment thread (i.e. not every third-level comment belongs to multiple second-level comments)
* One parent comment can have multiple, separate comment chains. 
* Comments appear on screen after posted (no redirect)
* Might need to draw a diagram.

### 7. User profile page
* User has unique profile photo and banner 
* Tabs on top bar: Overview (all posts and comments), Posts, Comments
* Button to follow the user
* Trophy case (bonus)

### Bonuses 
* Top nav bar has search function 
* Field name displays fully in input field before clicked on login/signup
* Error handing is specific to incorrect field, additional error styling 
* Sign up is multi-step process in modal (BIG bonus)
* Greeting message displays user's custom icon 
* Option to organize feed/subCattit posts by "Hot", "Best", "New", and "Controversial" (BIG bonus)
* Subcattit sidebar showing moderators, custom rules/links/flairs 
* Users can upload images/video/links (BIG BONUS)


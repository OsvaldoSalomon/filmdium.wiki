# User Stories

## Sign Up / Registration
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
 * When I'm on the /users/register page:
   * I would like to be able to enter my name, email, username, and preferred password on a clearly laid out form.
   * I would like the website to log me in upon successful completion of the sign-up form.
     * So that I can seamlessly access the site's functionality
   * After completion of the sign-up form I would like to be redirected to the main page.
 * When I enter invalid data on the sign-up form:
   * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
   * So that I can try again without needing to refill forms I entered valid data into.

## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /users/login page:
    * I would like to be able to enter my email/username and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
    * So that I can seamlessly access the site's functionality
    * After completion of the log in form I would like to be redirected to the main page.
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent Stories.
      * So that I can easily log out to keep my information secure.

## Create Stories
* As a logged in user, I want to be able to post new Stories.
  * When I'm on the /stories/new page:
    * I can write and submit a new Story.
      * So that I can share my thoughts with my friends.

## Viewing Stories
* As a logged in or logged out user, I want to be able to view a selection of the most recent Stories.
  * When I'm on the /stories page:
    * I can view the ten most recently posted Stories.
    * So that I can read and interact with the thoughts of my friends.
    * As a logged in or logged out user, I want to be able to view a specific Story and its associated comments and likes.
  * When I'm on the /stories/:id page:
    * I can view the content of the Story, as well as the associated comments and likes.
    * So that I can read and interact with the thoughts of my friends, and add my own thoughts in the comments.

## Updating Stories
* As a logged in user, I want to be able to edit my Stories by clicking an Edit button associated with the Story anywhere that Story appears.
  * When I'm on the /stories, /stories/:id, or /users/:id/stories pages:
    * When I click the "Edit" button a modal confirmation will be shown
    * I can click "Confirm Edit" to make permanent changes to Stories I have posted.
      * So that I can fix any errors I make in my Stories.

## Deleting Stories
* As a logged in user, I want to be able to delete my Stories by clicking an Delete button associated with the Story anywhere that Story appears.
  * When I'm on the /stories, /stories/:id, or /users/:id/stories pages:
    * When I click the "Delete" button a modal confirmation will be shown
    * I can click "Confirm Delete" to permanently delete a Story I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Create Comments
* As a logged in user, I want to be able to comment on stories.
  * When I'm on the /stories/:id page
    * I can write and submit a new comment.
      * So that I can share my thoughts with my friends.

## Viewing Comments
* As a logged in or logged out user, I want to be able to view the comments on a story.
  * When I'm on the /stories page:
    * I can view all the comments on each story.
    * So that I can read and interact with the thoughts of my friends.
    * As a logged in or logged out user, I want to be able to view a specific Story and its associated comments and likes.
  * When I'm on the /stories/:id page:
    * I can view the comments and likes of the story.
    * So that I can read and interact with the thoughts of my friends, and add my own thoughts in the comments.

## Updating Comments
* As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the Story anywhere that Story appears.
  * When I'm on the /stories, /stories/:id, or /users/:id/stories pages:
    * When I click the "Edit" button a modal confirmation will be shown
    * I can click "Confirm Edit" to make permanent changes to comments I have posted.
      * So that I can fix any errors I make in my comments.

## Deleting Comments
* As a logged in user, I want to be able to delete my comments by clicking an Delete button associated with the Story anywhere that Story appears.
  * When I'm on the /stories, /stories/:id, or /users/:id/stories pages:
    * When I click the "Delete" button a modal confirmation will be shown
    * I can click "Confirm Delete" to permanently delete a comment I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Create Likes
* As a logged in user, I want to be able to like on stories.
  * When I'm on the /stories/:id page
    * I can like the story.
      * So that I can support the story.

## Viewing Likes
* As a logged in or logged out user, I want to be able to view the likes on a story.
  * When I'm on the /stories page:
    * I can view all the likes on each story.
    * So that I can see which posts are more popular.
    * As a logged in or logged out user, I want to be able to view a specific Story and its associated comments and likes.
  * When I'm on the /stories/:id page:
    * I can view the comments and likes of the story.
    * So that I can read and interact with the thoughts of my friends by liking their stories.

## Deleting Likes
* As a logged in user, I want to be able to delete my likes by clicking an Delete button associated with the Story anywhere that Story appears.
  * When I'm on the /stories, /stories/:id, or /users/:id/stories pages:
    * I can click the like button to permanently delete the like I have posted.
     

# User-facing routes

## ```/login```
### Log in page
This page displays a log in form

* ```GET /login```
* ```POST /login```

## ```/signup```
This page displays a signup form.

### Sign up page
* ```GET /signup```
* ```POST /signup```

## ```/```
This page displays the ten most recent Stories and their Likes, as well as a navigation bar with login/signup or logout buttons. Each Story has an update and delete button if it belongs to the currently logged in user. Logged in users can like the Stories on this page.

* ```GET /stories/:id```
* ```POST /stories/:id/likes```
* ```DELETE /stories/:id/likes/:id```

## ```/stories/new```
This page displays a form with which a logged in user can craft a new Story, as well as a navigation bar with login/signup or logout buttons.

* ```POST /stories```

## ```/stories/:id```
This page displays individual Stories with associated Comments and Likes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the Story, this page also displays an update and delete button. Logged in users can Like the Story and Comments on this page, and can post Comments. The logged in owners of those Comments can update or delete them.

* ```GET /stories/:id```
* ```POST /stories/:id/likes```
* ```DELETE /stories/:id/likes/:id```
* ```POST /stories/:id/comments```
* ```DELETE /stories/:id/comments/:id```

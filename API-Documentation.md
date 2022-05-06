# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Comments
* A logged in user may create, edit and delete one of their own Comments, removing it from the list of visible Comments without causing a refresh/redirect.
  * ```PUT /api/comments/:id```
  * ```DELETE /api/comments/:id```

## Likes
* A logged in user may like or unlike a Story or Comment, removing it from the list of visible likes without causing a refresh/redirect.
  * ```POST /api/stories/:id```
  * ```DELETE /api/stories/:id```
  * ```POST /api/comments/:id```
  * ```DELETE /api/comments/:id```
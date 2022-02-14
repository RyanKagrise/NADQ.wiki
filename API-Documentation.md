# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Answers
* A logged in user may delete or edit one of their own answers, modifying the list of visible answers without causing a refresh/redirect.
    * `DELETE /api/answers/:id`
    * `PUT /api/answers/:id`

## Comments
* A logged in user may delete or edit one of their own comments, modifying the list of visible comments without causing a refresh/redirect.
    * `DELETE /api/comments/:id`
    * `PUT /api/comments/:id`
# User-facing routes

## `/login`

### Log in page

This page displays a log-in form

* `GET /login`
* `POST /login`

## `/signup`

### Sign up page

This page displays a sign-up form
* `GET /signup`
* `POST /signup`

## `/`

This page displays a search bar, a navigation bar with login/signup and logout buttons, and a button on the left labeled "tags" to allow visitors to view all possible question topics/tags.

* `GET /` 

## `/questions`

This page displays a list of the ten most recent questions, as well as a form with which a logged-in user can pose a new question, and a navigation bar with login/signup and logout buttons.

* `GET /questions`
* `POST /questions`

## `/questions/:id`

This page displays individual questions with associated answers (and comments on those answers), and a navigation bar with login/signup and logout buttons. If the logged-in user owns the question, this page also displays a delete button. Logged-in users can answer questions on this page, and can post comments on those answers. The logged-in owners of the questions can delete them; logged-in owners of answers and comments can also delete their respective answers and comments.

* `GET /questions/:id`
* `DELETE /questions/:id`

## `/questions/:id/answers`

This route allows logged-in users to post answers to a question.

* `POST /questions/:id/answers`

## `/questions/:topicId`

This route allows logged-in users to search for questions by topic/tag.

* `GET /questions/:topicId`

## `/answers/:id`

This route allows logged-in users to edit and delete their answers.

* `PUT /answers/:id`
* `DELETE /answers/:id`

## `/answers/:id/comments`

This route allows logged-in users to post comments on answers.

* `POST answers/:id/comments`

## `/comments/:id`

This route allows logged-in users to update and/or delete specific comments.

* `PUT /comments/:id`
* `DELETE /comments/:id`
# User-facing routes

## `/login`

### Log in page

This page displays a log-in form

* `GET users/login`
* `POST users/login`

## `/signup`

### Sign up page

This page displays a sign-up form
* `GET users/signup`
* `POST users/signup`

## `/`

This page display a navigation bar with a homepage, ask a question, search bar and logout buttons. on the left are a list of "topics" to allow visitors to view all possible questions related to the topics/tags. In the center of the page will display 3 of the most recently created comments in each topic.

* `GET /` 

## `/questions`

This page displays a form with which a logged-in user can pose a new question, and a navigation bar with homepage, ask a question, log out buttons and search bar.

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
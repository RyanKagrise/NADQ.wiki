# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the /signup page:
        * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.


### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the /login page:
        * I would like to be able to enter my email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the lob-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.


### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user.
            * So that I can test the site's features and functionality without needing to stop and enter credentials.


### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to a page displaying recent FILL.
            * So that I can easily log out to keep my information secure.


## Questions

### Create Questions
* As a logged in user, I want to be able to post new questions so that I can share my dumb question!
	- [ ] A button appears in the navigation for creating new question.
	- [ ] When the user clicks the button, they are redirected to a questions form.
	- [ ] When the user clicks the submit button, they are redirected to questions page.             

### Read Questions
* As a user, I want to be able to view questions and related answers that are posted so that I can view other peoples dumb questions!
	- [ ] The user can view a list of questions.
	- [ ] Each question contains a link that the user is able to click.
	- [ ] When the user clicks the link, they are redirected to that questions page.

### Delete Questions
* As a logged in user, I want to be able to delete my questions that were previously posted so that I can remove my dumb question and avoid shame!
	- [ ]  A button appears next to the question that allows the user to delete questions they have posted.
	- [ ] When the user clicks the button, it will remove the user's question.
	- [ ] After deletion, the user's question page is dynamically updated.

## Answers & Comments
### Create Answers & Comments
* As a logged in user, I want to be able to create answers and associated comments to questions that have been posted so that I can share dumb facts and/or my dumb opinion!
	- [ ] A button appears next to the question that allows the user to create answers and comment on other answers.
	- [ ] When the user clicks the button, it will open a text box that allow them to enter content.
	- [ ] Another button appears, that allows the user to submit their answer and/or comment.
	- [ ] After submission, the associated question page is dynamically updated with their input added. 

### Read Answers & Comments
* As a user, I want to be able to view answers and associated comments to questions that have been posted so that I view other peoples dumb facts and/or opinions!
	- [ ] The user can view answers and comments that are posted to specific questions.
	- [ ] The answers and comments will appear in a container below the question.

### Update Answers & Comments
* As a logged in user, I want to be able to edit the answers and associated comments I have posted prior so that I can share my even dumber opinion!
	- [ ] A button appears allowing the user to edit prior posted answers and/or comments that they authored. 
	- [ ] When the user clicks the button, the text box text persists and becomes malleable.
	- [ ] When the user clicks the submit button and the page is dynamically updates.

### Delete Answers & Comments
* As a logged in user, I want to be able to delete the answers and associated comments I have posted prior so that I can remove my dumb fact and/or opinion!
	- [ ]  A button appears next to the answer that allows the user to delete answers they have posted.
	- [ ] When the user clicks the button, it will remove the user's answer.
	- [ ] After deletion, the user's question page is dynamically updated.

## Search Questions

### Read Questions
* As a user, I want to be able to view questions and associated answers that are posted so that I can view other's dumb questions!
	- [ ] The user can input a query into a search bar.
	- [ ] A button appears allowing the user to submit their query.
	- [ ] The search bar uses the input to query the database for related material.
	- [ ] Upon completion, the user is redirected to a page with associated questions.

## Tags

### Read Tags
* As a logged in user, I would like to be able to search by topic/tag when looking for questions so that I can view dumb questions by category!
	- [ ] The user can select between a multitude tags that are contained with in a sidebar vertically along the page.
	- [ ] Each tag will represent a link to a list of associated questions.
	- [ ] The user will be redirected to the associated questions page after clicking any of the tag links. 

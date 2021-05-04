# User-facing routes
## /users/signup
### Sign up page
This page displays a signup form.
* GET /users/signup
* POST /users/signup
## /users/login
### Sign in page
This page displays a sign in form.
* GET /users/login
* POST /users/login
## /
### Landing page
This page displays the ten most recent questions, their authors, and scores, as well as a navigation bar with login/signup or logout buttons and a search bar. Logged in users can upvote and downvote questions on this page. All users can search on this page.
* GET /
* POST /questions/:id/vote
* DELETE /questions/:id/vote
## /askquestions
### Ask a question page
This page displays a form to ask a question.
* GET /askquestions
* POST /askquestions
## /searchresults
### Search results page
This page displays results of a search of the questions.
* GET /searchresults
* POST /searchresults
## /question/:id
### Individual page for each question
This page displays an individual question, its creator, its cumulative score, and all associated answers, as well as their creators and cumulative scores. It also displays a form for logged in users to answer questions. It will also display the site header with the login/signup or logout buttons and the search bar. This page also displays up and down vote buttons for the question itself and for each answer. Logged in users can vote on questions and answers. Votes will be added to the database and re-rendered on the page without a page refresh. Answers will be added to the page without a page refresh.
* GET /questions/:id
* POST /questions/:id/vote
* DELETE /questions/:id/vote
* POST /answers/:id/vote
* DELETE /answers/:id/vote
* POST /answerquestion


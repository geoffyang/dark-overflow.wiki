# Users
## Sign Up
* As an unregistered user, I want to be able to register an account, so I can log in and make posts and comments. 
* To sign up, I will be directed to the dedicated sign up page where a form will collect basic information - username, pass, email.
## Secure Sign In
* I will be able to sign in using my username and password.
* I will be directed to a dedicated sign-on page with a form. 
* The password should be matched against a salted and hashed password on the user table.
## Failed sign in
* If no username or password match the database entries, I will be redirected to the same route with an error message. 
# Questions
## Ask Questions
* This is a standalone route. 
* Registered users should be able to ask and categorize questions, through a form, and then be redirected to the question page.
## Filter Questions by Category
* When navigating to the root route, a user should be able to click a set of icons on the page, above the table of questions, that would perform a full refresh of the page, this function will filter down the list to questions only in my selected category.
## Vote on Questions
* I will be able to vote on the quality of a question by clicking one of two icons displayed adjacent to each answer. 
* The vote will be conducted via AJAX and will not refresh the page. 
* Voting without being an authenticated user will take me to the sign-in page.
## Top Questions
* When I navigate to this root route, the app will render top 10 questions (only titles will display, along with associated user that posed the question. 
* Top 10 will be determined by logic on the server and will likely be ranked by the most upvotes.
## Display Questions
* When I click a search result or navigate directly to a question ID, I will be taken to a display page for the individual question. 
* The page will display question title, question text, answers ordered by upvote, and a text input form to submit my own answer. 
* Non authenticated users will be directed to the secure sign in page, and will be redirected to the question page after signing in.
# Answers
## Add Answers
* Registered users should be able to answer questions. 
* They will start at the individual question page and have a placeholder input box to fill out.
## Vote on Answers
* I will be able to vote on the quality of an answer by clicking one of two icons displayed adjacent to each answer. 
* The vote will be conducted via AJAX and will not refresh the page. 
* Voting without being an authenticated user will take me to the sign-in page.
## Rank Answers
* When I view any question page, I will see the related answers, ordered by upvote count. 
* The ordering will be conducted by server-side logic and displayed dynamically.
# Search
## Search Questions
* All website users, signed in or not, should be able to search by category or keyword and have pertinent results shown. 
* The search bar should be in the header and available on all pages.
## Search Result Display
* After submitting a search query in the search bar, I will be redirected to a standalone search display page that will display, in table form, question titles, a short blurb of the question text, and the number of answers.
# Code Snippets
## Add Code Snippets to Questions
* I will be able to initiate code snippet or code block formatting by typing three backticks when typing into a form. 
* This styling will not be visible while typing into a form but will render after form submission. 
* Code snippets will be formatted with grey backgrounds and a differentiated font.
## Add Code Snippets to Answers
* I will be able to initiate code snippet or code block formatting by typing three backticks when typing into a form. 
* This styling will not be visible while typing into a form but will render after form submission. 
* Code snippets will be formatted with grey backgrounds and a differentiated font.
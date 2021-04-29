# API Routes

## Votes for questions	
A logged in user can vote on question. The user can un-upvote as well.	
### Routes
* POST /api/question/:id/vote
* DELETE /api/question/:id/vote
"
## Votes for answers	
A logged in user can vote on answers. The user can un-upvote as well.	
### Routes
* POST /api/answer/:id/vote
* DELETE /api/answer/:id/vote

## Answering a question	
This is a form element that can post. This will trigger database updates and the DOM will re-render the div listing all the answers.	
### Routes
* POST /api/answer/:id
* DELETE /api/answer/:id

# users
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| username    | string    | not null, unique      |
| firstName   | string    | not null              |
| lastName    | string    | not null              |
| email       | string    | not null, unique      |
| needsjob    | boolean   | not null              |
| offeringjob | boolean   | not null              |
| score       | integer   | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |
* index on email, unique: true

# questions
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| text        | text      | not null              |
| score       | integer   | not null              |
| userId      | integer   | not null, foreign key |
| categoryId  | integer   | not null, foreign key |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |
* userId references users table
* categoryId references categories table

# answers
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| text        | text      | not null              |
| score       | integer   | not null              |
| questionId  | integer   | not null, foreign key |
| userId      | integer   | not null, foreign key |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |
* questionId references questions table
* userId references users table

# comments
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| text        | text      | not null              |
| score       | integer   | not null              |
| answerId    | integer   | not null, foreign key |
| userId      | integer   | not null, foreign key |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |
* answerId references answers table
* userId references users table

# categories
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |

# questionVotes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| voteSum     | integer   | not null              |
| userId      | integer   | not null, foreign key |
| questionId  | integer   | not null, foreign key |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |
* userId references users table
* questionId references questions table
* index on questionId

# answerVotes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| voteSum     | integer   | not null              |
| userId      | integer   | not null, foreign key |
| answerId    | integer   | not null, foreign key |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |
* userId references users table
* answerId references answers table
* index on answerId

# commentVotes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| voteSum     | integer   | not null              |
| userId      | integer   | not null, foreign key |
| commentId   | integer   | not null, foreign key |
| createdAt   | datetime  | not null              |
| updatedAt   | datetime  | not null              |
* userId references users table
* commentId references comments table
* index on commentId
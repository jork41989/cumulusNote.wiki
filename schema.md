# Database Schema

## users

|**column name**|**data type**|**details**|
| ------------- |:----------:|:-------|
|id             | intiger     | not null, primary key|
|username	| string      | not null, indexed, unique|
|email |	string	| not null, indexed, unique|
|password_digest |	string	| not null|
|session_token |	string	| not null, indexed, unique|
|created_at |	datetime	| not null|
|updated_at |	datetime	| not null|

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## songs

|**column name**|**data type**|**details**|
| ------------- |:----------:|:-------|
|id             | intiger     | not null, primary key|
|name	| string      | not null, indexed|
|user_id |	intiger	| not null, indexed, foreign key|
|created_at |	datetime	| not null|
|updated_at |	datetime	| not null|

* index on user_id
* index on name
* user_id references users


## comments

|**column name**|**data type**|**details**|
| ------------- |:----------:|:-------|
|id             | intiger     | not null, primary key|
|body	| string      | not null|
|user_id |	intiger	| not null, indexed, foreign key|
|parent_comment |	intiger	| not null, indexed, foreign key|
|song_id |	intiger	| not null, indexed,  foreign key|
|created_at |	datetime	| not null|
|updated_at |	datetime	| not null|

* index on user_id
* index on parent_comment
* index on song_id 
* user_id references users




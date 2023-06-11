# Postgres Database Schema

## `users`
column name     | data type | details
----------------|-----------|-----------------------
`id `             | bigint  | not null, primary key
`username  `      | string    | not null, indexed, unique
`email  `    | string    | not null, unique
`first_name  `    | string    | not null
`last_name  `    | string    | not null
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at` | string    | not null
`updated_at` | string    | not null

* index on `username, unique: true`
* index on `session_token, unique: true`
* has_many `reblogs`
* has_many `posts`
* has_many `likes`
* has_many `comments`
* has_many `follows`
* has_many `followers`
* has_many `sent_messages`
* has_many `received_messages`

## `follows`
column name     | data type | details
----------------|-----------|-----------------------
`id`|bigint| not null, indexed, foreign key
`user_id`|bigint| not null, index, foreign key
`follower_id`|bigin|not null, index, foreign key

* belongs_to `user`
* belongs_to `follower`
* index on `follower_id, user_id, unique: true`

## `likes`
column name     | data type | details
----------------|-----------|-----------------------
`id` | bigint| not null, primary key
`liker_id`| bigint | not null, indexed, foreign key
`post_id`|bigint| not null, indexed, foreign key
`created_at` | string    | not null
`updated_at` | string    | not null

* belongs_to `liker`
* belongs_to `post`
* index on `user_id, post_id, unique: true`

## `posts`
column name     | data type | details
----------------|-----------|-----------------------
`id` | bigint| not null, primary key
`author_id`| bigint | not null, indexed, foreign key
`title`| string | 
`content`| text | not null| 
`created_at` | string    | not null
`updated_at` | string    | not null

* index on `author_id`
* index on `title`
* has_many `reblogs`
* has_many `comments`
* has_many `likes`
* belongs_to `user`

## Reblogs
column name     | data type | details
----------------|-----------|-----------------------
`id` | bigint | not null, indexed, foreign key
`reblogger_id` | bigint| not null, indexed, foreign key
`post_id` | bigint| not null, indexed, foreign key 
`created_at` | string    | not null
`updated_at` | string    | not null

* index on `reposter_id, post_id, unique true`
* belongs_to `user`
* belongs_to `post`


## `comments`
column name     | data type | details
----------------|-----------|-----------------------
`id` | bigint | not null, indexed, foreign key
`commenter_id` | bigint| not null, indexed, foreign key
`post_id` | bigint| not null, indexed, foreign key 
`content` | text| not null
`comment_id`| bigint| foreign key
`created_at` | string    | not null
`updated_at` | string    | not null

* belongs_to `user`
* belongs_to `post`
* belongs_to `comment`

## `direct Messages` (BONUS FEATURE)
column name     | data type | details
----------------|-----------|-----------------------
`id` | bigint | not null, indexed, foreign key
`sender_id` | bigint| not null, indexed, foreign key
`recipient_id` | bigint| not null, indexed, foreign key 
`content` | text| not null
`comment_id`| bigint| foreign key
`created_at` | string    | not null
`updated_at` | string    | not null

* belongs_to `sender`
* belongs_to `recipient`






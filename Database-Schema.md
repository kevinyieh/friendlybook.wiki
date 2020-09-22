# Postgres Database Schema
## `users` ##
| column_name | data_type | details |
|---|---|---|
| id | integer | not null, primary key |
| first_name | string | not null|
| last_name | string | not null|
| email | string  | not null, indexed, unique |
| password_digest | string  | not null |
| session_token | string  | not null, indexed, unique |
| birthdate | date | not null |
| gender | string  | not null |
| pronoun | string  | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* index on `email`, `unique: true`
* index on `session_token`, `unique: true`

## `friends` ##
| column_name | data_type | details |
|---|---|---|
| id | integer | not null, primary key |
| user_id | integer| not null, foreign key |
| friend_id | integer | not null, foreign key |
| pending | boolean | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `user_id` references `users`
* `friend_id` references `users`

## `posts` ##
| column_name | data_type | details |
|---|---|---|
| id | integer | not null, primary key |
| post | text | not null |
| user_id | integer | not null, foreign_key |
| wall_id | integer | not null, foreign_key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `user_id` references `users`
* `wall_id` references `users`

## `comments` ##
| column_name | data_type | details |
|---|---|---|
| id | integer | not null, primary key |
| comment | text | not null |
| user_id | integer | not null, foreign_key |
| post_id | integer | not null, foreign_key |
| parent_comment_id | integer | foreign_key |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `user_id` references `users`
* `post_id` references `posts`
* `parent_comment_id ` references `comments`

## `likes` ##
| column_name | data_type | details |
|---|---|---|
| id | integer | not null, primary key |
| user_id | integer | not null, foreign_key |
| likeable_id | integer | not null, foreign_key |
| likeable_type | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `user_id` references `users`
* `likeable_id ` references `posts` or `comments`

## `notifications` ##
| column_name | data_type | details |
|---|---|---|
| id | integer | not null, primary key |
| user_id | integer | not null, foreign_key |
| notifiable_id | integer | not null, foreign_key |
| notifiable_type | string | not null |
| read | boolean | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

* `user_id` references `users`
* `notifiable_id ` references `posts`, `comments` or `pending_friends`
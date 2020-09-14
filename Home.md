# Postgres Database Schema
## users ##
| column_name | data_type | details |
|---|---|---|
| id | integer | not null, primary key |
| username | string | not null, unique |
| email | string  | not null, unique |
| password_digest | string  | not null |
| session_token | string  | not null, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## friends ##
| column_name | data_type | details |
|---|---|---|
| id | integer | not null, primary key |
| user_id | integer| not null, foreign key |
| friend_id | integer | not null, foreign key |

## pending_friends ##
| column_name | data_type | details |
|---|---|---|
| id | integer | not null, primary key |
| user_id | integer| not null, foreign key |
| pending_friend | integer | not null, foreign key |

## posts ##
| column_name | data_type | details |
|---|---|---|
| id | integer | not null, primary key |
| post | text | not null |
| user_id | integer | not null, foreign_key |

## comments ##
| column_name | data_type | details |
|---|---|---|
| id | integer | not null, primary key |
| comment | text | not null |
| user_id | integer | not null, foreign_key |
| post_id | integer | not null, foreign_key |
| parent_comment_id | integer | foreign_key |

## likes ##
| column_name | data_type | details |
|---|---|---|
| id | integer | not null, primary key |
| user_id | integer | not null, foreign_key |
| likeable_id | integer | not null, foreign_key |
| likeable_type | string | not null |

## notifications ##
| column_name | data_type | details |
|---|---|---|
| id | integer | not null, primary key |
| user_id | integer | not null, foreign_key |
| notifiable_id | integer | not null, foreign_key |
| notifiable_type | string | not null |
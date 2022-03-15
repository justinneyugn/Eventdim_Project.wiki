# Postgres Database Schema
## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id `             | integer   | not null, primary key     |
| `email`          | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many events`

## `events`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `details`     | string    | not null                       |
| `date`        | string    | not null
| `creator_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `creator_id` references `users`
* index on `creator_id`
* `belongs_to creator`

## `likes`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `event_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id` references `users`
* `event_id` references `events`
* index on `[:event_id, :user_id], unique: true`
* `belongs_to event`
* `belongs_to user`

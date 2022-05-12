# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many messages`
+ `has_many reactions`

## `servers`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `owner_id`        | integer   | not null                  |
| `name`            | string    | not null                  |
| `icon`            | string    |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `channels`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `server_id`       | integer   | not null                  |
| `name`            | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `messages`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`         | integer   | not null, primary key     |
| `replied_to_id`   | integer   |                           |
| `body`            | string    | not null                  |
| `channel_id`      | integer   |                           |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `has_many reactions`
+ `has_many replies`
+ `belongs_to user`




## `reactions`

| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `type`            | string    | not null, primary key     |
| `user_id`         | integer   | not null, primary key     |
| `post_id`         | integer   | not null, primary key     |      
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `belongs_to user`
+ `belongs_to post`
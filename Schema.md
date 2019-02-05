# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `bio`             | text      | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
  

## `groups`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `description`        | text      | not null                       |
| `city`               | string    | not null                       |
| `latitude`           | float     | not null                       |
| `longitude`          | float     | not null                       |
| `organizer_id`       | integer   | not null, indexed, foreign key |
| `interest_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `organizer_id` references `users` 

## `memberships`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | primary key               |
| `user_id`         | integer   | not null, foreign key     |
| `group_id`        | integer   | not null, foreign key     |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `user_id` references `users`
+ `group_id` references `group`
  

## `events`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `host_id`            | integer   | not null, foreign key          |
| `group_id`           | integer   | not null, foreign key          |
| `title`              | string    | not null                       |
| `details`            | text      | not null                       |
| `address`            | string    | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `host_id` references `users`  
+ `group_id` references `groups`



## `rsvps`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `user_id`            | integer   | not null, foreign key          |
| `event_id`           | integer   | not null, foreign key          |
| `rsvp`               | boolean   | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |  

+ `user_id` references `users`  
+ `event_id` references `event`




# ---- BONUS -----

## `interests`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, foreign key          |
| `subject`            | string    | not null                       |

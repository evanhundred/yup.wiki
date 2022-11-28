# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reviews`
+ `has_many ratings`

## `businesses`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `name`            | string    | not null.                 |        
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `body`            | string    | not null                       |         
| `author_id`       | bigint    | not null, indexed, foreign key |
| `business_id`     | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `author_id` references `users`
+ `business_id` references `businesses`
+ index on `author_id`
+ index on `business_id`
+ `belongs_to author`

## `ratings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `rating`          | float     | not null                       |         
| `review_id`       | bigint    | not null                       |
| `author_id`       | bigint    | not null, indexed, foreign key |
| `business_id`     | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `review_id` references `reviews`
+ `author_id` references `users`
+ index on `review_id`
+ index on `author_id`
+ index on `business_id`
`belongs_to review`
`belongs_to user`

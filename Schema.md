# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `name`            | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `image_url`       | string    |                           |         
| `review_ids`      | array     |                           |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `name`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many reviews`
+ `has_many businesses`

## `businesses`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `name`            | string    | not null                  |
| `address`         | string    |                           |
| `phone`           | string    |                           |
| `image_url`       | string    |                           |
| `review_ids`      | array     |                           |
| `owner_id`        | bigint    | indexed, foreign key      |        
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

`owner_id` references `users`
+ `belongs_to owner, optional: true`
+ `has_many reviews`
+ `has_many reviewers, through: reviews, source: author`

## `reviews`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `rating`          | integer   | not null                       |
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
+ `belongs_to business`


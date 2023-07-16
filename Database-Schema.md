# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `name`            | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `created_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reviews`
* `has_one cart`

## `products`

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | bigint    | not null, primary key |
| `name`           | string    | not null              |
| `category`       | string    | not null              |
| `price`          | integer   | not null              |
| `rating`         | integer   | not null              |
| `details`        | string    | not null              |
| `flavor_options` | string    |                       |
| `size_options`   | string    |                       |
| `color_options`  | string    |                       |
| `created_at`     | datetime  | not null              |
| `created_at`     | datetime  | not null              |

* `has_many reviews`
* `has_many ratings`

## carts

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | bigint    | not null, primary key |
| `user_id`    | integer   | not null, indexed, foreign key     |
| `items`      | string    |                       |
| `total_cost` | integer   |                       |
| `created_at` | datetime  | not null              |
| `created_at` | datetime  | not null              |

* `user_id` references `users`
* `belongs_to user`


## `reviews`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | bigint    | not null, primary key          |
| `body`       | string    | not null                       |
| `author_id`  | integer   | not null, indexed, foreign key |
| `product_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `created_at` | datetime  | not null                       |

* `author_id` references `users`
* `product_id` references `products`
* `belongs_to author`
* `belongs_to product`

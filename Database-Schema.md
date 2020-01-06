# `users`

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| `id`            | integer  | not null, primary key |
| `username`     |string     |   not null, indexed, unique  |
| `email` | string     |    not null, indexed, unique  |
| `password_digest`    | string    |   not null |
| `session_token` | string      |    not null, indexed, unique  |
| `created_at`     | datetime     |   not null  |
| `updated_at` | datetime     |    not null |

# `store`

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| `id`      | integer | not null, primary key |
| `user_id`      | integer      |   not null, indexed, foreign key |
| `store_name`  | string | not null, indexed |
| `description` | string   |    not null |
| `product_id` | integer | not null, indexed, foreign key|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


# `comments/reviews`

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| `id`      | integer | not null, primary key |
| `body`      | string      |   not null |
| `rating`  | integer | not null |
| `user_id` | integer      |    not null, indexed, foreign key  |
| `product_id` | integer | not null, indexed, foreign key|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* author_id references users
* product_id references products

# `products`

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| `id` | integer | not null, indexed, primary key |
| `product_name`      | string | not null, indexed  |
|`description`| string| not null|
| `price` | integer | not null |
| `store_id` | integer | not null, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* store_id references shops

# `shopping cart items`

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| `id` | integer | not null, indexed, primary key |
| `user_id`      | integer | not null, indexed, foreign key  |
|`product_id`| integer| not null, foreign key|
| `quantity` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* user_id references users
* product_id references products


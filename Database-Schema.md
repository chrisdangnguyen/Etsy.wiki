# users

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer  | not null, primary key |
| username     |string     |   not null, indexed, unique  |
| email | string     |    not null, indexed, unique  |
| password_digest    | string    |   not null |
| session_token | string      |    not null, indexed, unique  |
| created_at     | datetime     |   not null  |
| email | datetime     |    not null |

# comments

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id      | integer | not null, primary key |
| body      | string      |   not null |
| review  | integer | not null |
| author_id | integer      |    not null, indexed, foreign key  |
| product_id | integer | not null, indexed, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

author_id references users
product_id references products
---

# products

| column name   | data type     | details|
| ------------- |:-------------:| -----: |
| id | integer | not null, indexed, primary key |
| name      | string | not null, indexed  |
| price | integer | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |


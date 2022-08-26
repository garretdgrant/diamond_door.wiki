# DiamondDoor Schema

## `users`

| **column name**   | **data type** | **description**           |
|-------------------|---------------|---------------------------|
| `id`              | bigint        | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
|                   |               |                           |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many jobs`
* `has_many reviews`
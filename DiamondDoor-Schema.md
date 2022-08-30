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
* `has many saves`

## `saves`

| **column name** | **data type** | **description**       |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `user_id`       | bigint        | not null, foreign key |
| `job_id`        | bigint        | not null, foreign key |

* index on `scope [user_id, job_id], unique: true`
* `belongs_to` jobs
* `belongs_to` users

## `jobs`

| **column name** | **data type** | **description**       |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `title`         | string        | not null              |
| `details`       | string        | not null              |
| `salary`        | integer       |                       |
| `company_id`    | bigint        | not null, foreign key |

* `belongs_to` companies

## `reviews`

| **column name** | **data type** | **description**       |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `company_id`    | bigint        | not null, foreign key |
| `body`          | string        | not null              |
| `rating`        | integer       | not null              |
| `user_id`       | bigint        | not null, foreign key |

* index on `scope [company_id, user_id], unique: true`
* `belongs_to` companies
* `belongs_to` users

## `companies`

| **column name** | **data type** | **description**       |
|-----------------|---------------|-----------------------|
| `id`            | bigint        | not null, primary key |
| `name`          | string        | not null              |
| `about`         | string        | not null              |
| `website`       | string        | not null              |

* index on `name, unique: true`
* `has_many` reviews
* `has_many` jobs




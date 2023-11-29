
## `users`

| column name       | data type | details                |
|-------------------|-----------|------------------------|
| id                | integer   | not null, primary key  |
| username          | string    | not null, unique       |
| email             | string    | not null, unique       |
| hashed_password   | string    | not null               |
| first_name        | string    | not null               |
| last_name         | string    |                        |
| user_credit       | float     |                        |

## `projects`

| column name       | data type | details                |
|-------------------|-----------|------------------------|
| id                | integer   | not null, primary key  |
| user_id           | integer   | not null, foreign key  |
| title             | string    | not null               |
| descriiption      | string    | not null               |
| project_image     | string    | not null               |
| project_video     | string    |                        |
| category          | string    | not null               |
| goal              | float     | not null               |
| launch_date       | datetime  |                        |
| end_date          | datetime  |                        |

* `user_id` references `users` table

## `rewards`

| column name       | data type | details                |
|-------------------|-----------|------------------------|
| id                | integer   | not null, primary key  |
| project_id        | integer   | not null, foreign key  |
| image             | string    | not null               |
| title             | string    | not null               |
| description       | string    |                        |
| amount            | float     | not null               |

* `project_id` references `projects`

## `reward_items`

| column name       | data type | details                |
|-------------------|-----------|------------------------|
| id                | integer   | not null, primary key  |
| reward_id         | integer   | not null, foreign key  |
| name              | string    | not null               |
| image             | string    |                        |

* `reward_id` references `rewards` table

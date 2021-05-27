## `users`
| **Column Name**   | **Data Type** | **Details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, PK              |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

## `holdings`
| **Column Name** | **Data Type** | **Details**  |
|-----------------|---------------|--------------|
| `id`            | integer       | not null, PK |
| `user_id`       | integer       | not null, indexed, FK |
| `crypto_id`     | integer       | not null, indexed, FK |
| `amount`        | integer       | not null     |
| `created_at`    | datetime      | not null     |
| `updated_at`    | datetime      | not null     |

* index on [`user_id`, `crypto_id`]
* `user_id references user table`
* `crypto_id references coins table`


## `transactions`
| **Column Name** | **Data Type** | **Details**  |
|-----------------|---------------|--------------|
| `id`            | integer       | not null, PK |
| `sender_id`     | integer       | not null, indexed, FK |
| `receiver_id`   | integer       | not null, indexed, FK |
| `crypto_id`     | integer       | not null     |
| `amount`        | integer       | not null     |
| `created_at`    | datetime      | not null     |
| `updated_at`    | datetime      | not null     |

* index on [`sender_id`, `receiver_id`], references user table
 

## `coins`
| **Column Name** | **Data Type** | **Details**       |
|-----------------|---------------|-------------------|
| `id`            | integer       | not null, PK      |
| `name`   | string       | not null, indexed, unique |
| `shorthand` | string | not null |
| `image_url`    | string      | not null          |
| `created_at`    | datetime      | not null          |
| `updated_at`    | datetime      | not null          |

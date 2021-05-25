## `Users`
| **Column Name**   | **Data Type** | **Details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, PK              |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

## `Holdings`
| **Column Name** | **Data Type** | **Details**  |
|-----------------|---------------|--------------|
| `id`            | integer       | not null, PK |
| `user_id`       | integer       | not null, indexed, FK |
| `crypto_id`     | integer       | not null, indexed, FK |
| `amount`        | integer       | not null     |
| `created_at`    | datetime      | not null     |
| `updated_at`    | datetime      | not null     |

*index on [`user_id`, `crypto_id`]

## `Transactions`
| **Column Name** | **Data Type** | **Details**  |
|-----------------|---------------|--------------|
| `id`            | integer       | not null, PK |
| `sender_id`     | integer       | not null, indexed, FK |
| `receiver_id`   | integer       | not null, indexed, FK |
| `crypto_id`     | integer       | not null     |
| `amount`        | integer       | not null     |
| `created_at`    | datetime      | not null     |
| `updated_at`    | datetime      | not null     |

*index on [`sender_id`, `receiver_id`]

## `Coins`
| **Column Name** | **Data Type** | **Details**       |
|-----------------|---------------|-------------------|
| `id`            | integer       | not null, PK      |
| `crypto_name`   | string       | not null, indexed, unique |
| `created_at`    | datetime      | not null          |
| `updated_at`    | datetime      | not null          |

## `Price_history`
| **Column Name** | **Data Type** | **Details**  |
|-----------------|---------------|--------------|
| `coin_id`            | integer       | not null, FK, indexed |
| `price`      | integer       | not null,|
| `date`      | datetime       | not null,|
| `created_at`    | datetime      | not null     |
| `updated_at`    | datetime      | not null     |
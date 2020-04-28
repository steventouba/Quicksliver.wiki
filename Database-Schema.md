**`users`**
| `column name`     | `data type`   | `details`                      |
| :------------------:|:-------------:| :------------------------------:|
| `id`              | integer       | not null, primary key          |
| `usernmame`       | string        | not null, indexed, unique true |
| `email`           | string        | not null, indexed, unique true |
| `password_digest` | string        | not null                       |
| `session_token`   | string        | not null, indexed, unique      |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

**`messages`**
| `column name`     | `data type`   | `details`                 |
| :------------------:|:-------------:| :-------------------------:|
| `id`         | integer       | not null, primary key          |
| `body`       | text          | not null                       |
| `author_id`  | integer       | not null, indexed, foreign key |
| `channel_id` | integer       | not null, indexed, foreign key |
| `created_at` | datetime      | not null                       |
| `updated_at` | datetime      | not null                       |
* `author_id` references `users`
* `channel_id` references `channels`

**`channels`**
| `column name`| `data type`   | `details`                      |
| :-------------:|:-------------:| :---------------------------:|
| `id`         | integer       | not null, primary key          |
| `name`       | text          | not null, unique               |
| `creator_id` | integer       | indexed, foreign key           |
| `type`       | ENUM          | not null                       |
| `is_private?`| boolean       | not null                       |
| `created_at` | datetime      | not null                       |
| `updated_at` | datetime      | not null                       |
* `creator_id` references `users`
* `type` can be 0: channel or 1: direct message

**`channel_memberships`**
| `column name`| `data type`   | `details`                      |
| :-------------:|:-------------:| :-----------------------------:|
| `id`         | integer       | not null, primary key          |
| `user_id`    | integer       | not null, indexed, foreign key |
| `channel_id` | integer       | not null, indexed, foreign key |
| `is_admin?`  | boolean       | not null                       |
| `created_at` | datetime      | not null                       |
| `updated_at` | datetime      | not null                       |
* `user_id` references `users`
* `channel_id` references `channels`
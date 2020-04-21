**users**
| `column name`     | `data type`   | `details`                      |
| :------------------:|:-------------:| :------------------------------:|
| `id`              | integer       | not null, primary key          |
| `usernmame`       | text          | not null, indexed, unique true |
| `email`           | text          | not null, indexed, unique true |
| `password_digest` | text          | not null                       |
| `session_token`   | text          | not null, indexed, unique      |
| `created_at`      | datetime      | not null                       |
| `updated_at`      | datetime      | not null                       |

**messages**
| `column name`     | `data type`   | `details`                 |
| :------------------:|:-------------:| :-------------------------:|
| `id`         | integer       | not null, primary key          |
| `body`       | text          | not null                       |
| `author_id`  | integer       | not null, indexed, foreign key |
| `channel_id` | integer       | not null, indexed, foreign key |
| `created_at` | datetime      | not null                       |
| `updated_at` | datetime      | not null                       |

**channels**
| `column name`| `data type`   | `details`                      |
| :-------------:|:-------------:| :------------------------------:|
| `id`         | integer       | not null, primary key          |
| `name`       | text          | not null, unique               |
| `creator_id` | integer       | indexed, foreign key           |
| `is_private?`| boolean       | not null                       |
| `created_at` | datetime      | not null                       |
| `updated_at` | datetime      | not null                       |

**channel_memberships**
| `column name`| `data type`   | `details`                      |
| :-------------:|:-------------:| :-----------------------------:|
| `id`         | integer       | not null, primary key          |
| `user_id`    | integer       | indexed, foreign key           |
| `channel_id` | boolean       | not null                       |
| `is_admin?`  | boolean       | not null                       |
| `created_at` | datetime      | not null                       |
| `updated_at` | datetime      | not null                       |
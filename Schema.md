# Database Schema
## `users`
|    Column Name    | Data Type |          Details          |
|:-----------------:|:---------:|:-------------------------:|
| `id`              |  integer  | not null, primary key     |
| `name`        |   string  | not null, indexed, unique |
| `email`           |   string  | not null, indexed, unique |
| `password_digest` |   string  | not null                  |
| `session_token`   |   string  | not null, indexed, unique |
| `created_at`      |  datetime | not null                  |
| `updated_at`      |  datetime | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `videos`
|  Column Name  | Data Type |             Details            |
|:-------------:|:---------:|:------------------------------:|
| `id`          |  integer  | not null, primary key          |
| `title`       |   string  | not null, indexed              |
| `description` |    text   |                                |
| `privacy`     |   string  |                                |
| `tags`        |   string  |                                |
| `language`    |   string  |                                |
| `content_rate`|  boolean  | default false                  |
| `owner_id`    |  integer  | not null, indexed, foreign key |
| `created_at`  |  datetime | not null                       |
| `updated_at`  |  datetime | not null                       |

* `owner_id` references `users`
* index on `owner`
* index on `title`

## `likes`
|  Column Name | Data Type |             Details            |
|:------------:|:---------:|:------------------------------:|
| `id`         |  integer  | not null, primary key          |
| `video_id`   |  integer  | not null, indexed, foreign key |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `created_at` |  datetime | not null                       |
| `updated_at` |  datetime | not null                       |

* `video_id` references `videos`
* `user_id` references `users`
* index on `[:video_id, :user_id], unique: true`

// We don't need a separate index for `video_id` or `user_id` because the combination index adds them for us.

## `comments`
|  Column Name | Data Type |             Details            |
|:------------:|:---------:|:------------------------------:|
| `id`         |  integer  | not null, primary key          |
| `video_id`   |  integer  | not null, indexed, foreign key |
| `user_id`    |  integer  | not null, indexed, foreign key |
| `comment_id` |  integer  | indexed, foreign key           |
|    `body`    |    text   | not null                       |
| `created_at` |  datetime | not null                       |
| `updated_at` | datetime  | not null                       |

* `video_id` references `videos`
* `user_id` references `users`
* `comment_id` references `comments`
* index on `video_id`
* index on `user_id`
* index on `comment_id`
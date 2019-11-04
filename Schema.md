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
|  Column Name   | Data Type |             Details            |
|:--------------:|:---------:|:------------------------------:|
| `id`           |  integer  | not null, primary key          |
| `likable_id`   |  bigint   | not null, indexed, foreign key |
| `likeable_type`|  string   | not null, indexed, foreign key |
| `created_at`   |  datetime | not null                       |
| `updated_at`   |  datetime | not null                       |

* `likeable_id` is a `polymorphic association`
* `likeable_id` and `lkeable_type` created using `t.references` migration form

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
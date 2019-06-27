## `users`

| Column Name      | Data Type     | Details                      |
| -----------------|:-------------:| ----------------------------:|
| `id`             | integer       | not null, primary key        |
| `username`       | string        | not null, indexed, unique    |
| `email`          | string        | not null, indexed, unique    |
| `password_digest`| string        | not null                     |
| `session_token`  | string        | not null, indexed, unique    |
| `created_at`     | datetime      | not null                     |
| `updated_at`     | datetime      | not null                     |


## `songs`

| Column Name     | Data Type     | Details                      |
| ----------------|:-------------:| ----------------------------:|
| `id`            | integer       | not null, primary key        |
| `title`         | string        | not null,  indexed           |
| `album_id`      | integer       | not null,  indexed           |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |


## `albums`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `title`           | string        | not null,  indexed           |
| `year`            | integer       | not null                     |
| `genre`           | string        | not null                     |
| `artist_id`       | integer       | not null                     |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

## `artists`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `name`            | string        | not null,  indexed           |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

## `playlists`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `title`           | string        | not null,  indexed, unique   |
| `user_id`         | integer       | not null,  indexed, unique   |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

## `playlist_songs`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `playlist_id`     | integer       | not null, indexed, unique    |
| `song_id`         | integer       | not null, indexed, unique    |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

## `user_follows`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `follower_id`     | integer       | not null, indexed, unique    |
| `followee_id`     | integer       | not null, indexed, unique    |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

## `playlist_follows`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `playlist_id`     | integer       | not null, indexed, unique    |
| `follower_id`     | integer       | not null, indexed, unique    |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

## `recently_played`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `user_id`         | integer       | not null, indexed, unique    |
| `title`           | string        | not null                     |
| `table`           | string        | not null                     |
| `table_id`        | integer       | not null, indexed, unique    |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

## `album_likes`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `album_id`        | integer       | not null, indexed, unique    |
| `user_id`         | integer       | not null, indexed, unique    |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

## `artist_likes`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `artist_id`       | integer       | not null, indexed, unique    |
| `user_id`         | integer       | not null, indexed, unique    |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

## `song_likes`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `song_id`         | integer       | not null, indexed, unique    |
| `user_id`         | integer       | not null, indexed, unique    |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |
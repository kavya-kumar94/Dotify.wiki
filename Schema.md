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

* indexing on `username`, `email`, and `session_token`
* users have many playlists and followers

## `songs`

| Column Name     | Data Type     | Details                        |
| ----------------|:-------------:| ------------------------------:|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null,  indexed             |
| `album_id`      | integer       | not null,  indexed, foreign key|
| `genre_id`      | integer       | not null,  indexed, foreign key|
| `duration`      | integer       |                                |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
 
* indexing on `title`, `album_id`, and `genre_id`
* songs belong to an album
* songs belong to a genre

## `albums`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `title`           | string        | not null,  indexed           |
| `year`            | integer       | not null                     |
| `genre_id`        | integer       | not null, foreign key        |
| `artist_id`       | integer       | not null, foreign key        |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

* indexing on `title`, `genre_id`, and `artist_id`
* albums belong to an artist
* albums have many songs
* albums belong to a genre

## `artists`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `name`            | string        | not null,  indexed           |
| `genre_id`      | integer       | not null,  indexed, foreign key|
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

* indexing on `name` and `genre_id`
* artists have many albums
* artists belong to a genre

## `playlists`

| Column Name       | Data Type     | Details                                |
| ------------------|:-------------:| --------------------------------------:|
| `id`              | integer       | not null, primary key                  |
| `title`           | string        | not null,  indexed, unique             |
| `creator_id`      | integer       | not null,  indexed, unique, foreign key|
| `created_at`      | datetime      | not null                               |
| `updated_at`      | datetime      | not null                               |

* indexing on `title` and `creator_id`
* playlists belong to a creator

## `playlist_songs`

| Column Name       | Data Type     | Details                                   |
| ------------------|:-------------:| -----------------------------------------:|
| `id`              | integer       | not null, primary key                     |
| `playlist_id`     | integer       | not null, indexed, unique, foreign key    |
| `song_id`         | integer       | not null, indexed, unique, foreign key    |
| `created_at`      | datetime      | not null                                  |
| `updated_at`      | datetime      | not null                                  |

* indexing on `playlist_id` and `song_id`
* playlists have many songs
* songs belong to a playlist

## `user_follows`

| Column Name       | Data Type     | Details                                   |
| ------------------|:-------------:| -----------------------------------------:|
| `id`              | integer       | not null, primary key                     |
| `follower_id`     | integer       | not null, indexed, unique, foreign key    |
| `followee_id`     | integer       | not null, indexed, unique, foreign key    |
| `created_at`      | datetime      | not null                                  |
| `updated_at`      | datetime      | not null                      |
        
* indexing on `follower_id` and `followee_id`
* users have many followers

## `playlist_follows`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `playlist_id`     | integer       | not null, indexed, unique, foreign key    |
| `follower_id`     | integer       | not null, indexed, unique, foreign key    |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

* indexing on `playlist_id` and `follower_id`
* playlists have many followers

## `recently_played`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `user_id`         | integer       | not null, indexed, unique, foreign key    |
| `title`           | string        | not null                     |
| `type`            | string        | not null                     |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

* indexing on `user_id` and `type_id`

## `album_likes`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `album_id`        | integer       | not null, indexed, unique, foreign key    |
| `user_id`         | integer       | not null, indexed, unique, foreign key    |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

* indexing on `album_id` and `user_id`
* Joins table for album_likes and users

## `artist_likes`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `artist_id`       | integer       | not null, indexed, unique, foreign key    |
| `user_id`         | integer       | not null, indexed, unique    |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

* indexing on `artist_id` and `user_id`
* Joins table for artist_likes and users

## `song_likes`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `song_id`         | integer       | not null, indexed, unique, foreign key    |
| `user_id`         | integer       | not null, indexed, unique, foreign key    |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

* indexing on `song_id` and `user_id`
* Joins table for song_likes and users

## `genres`

| Column Name       | Data Type     | Details                      |
| ------------------|:-------------:| ----------------------------:|
| `id`              | integer       | not null, primary key        |
| `name`            | string        | not null, unique             |
* genres have many albums, artists, and songs
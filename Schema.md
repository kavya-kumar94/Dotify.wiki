## `users`

| Column Name     | Data Type     | Details                      |
| ----------------|:-------------:| ----------------------------:|
| id              | integer       | not null, primary key        |
| username        | string        | not null, indexed, unique    |
| password_digest | string        | not null                     |
| session_token   | string        | not null                     |
| created_at      | datetime      | not null                     |
| updated_at      | datetime      | not null                     |


## `songs`

| Column Name     | Data Type     | Details                      |
| ----------------|:-------------:| ----------------------------:|
| id              | integer       | not null, primary key        |
| title           | string        | not null,  indexed           |
| album_id        | integer       | not null                     |
| created_at      | datetime      | not null                     |
| updated_at      | datetime      | not null                     |


## `albums`

| Column Name     | Data Type     | Details                      |
| ----------------|:-------------:| ----------------------------:|
| id              | integer       | not null, primary key        |
| title           | string        | not null,  indexed           |
| year            | integer       | not null                     |
| genre           | string        | not null                     |
| album_id        | integer       | not null                     |
| created_at      | datetime      | not null                     |
| updated_at      | datetime      | not null                     |

## `artists`

| Column Name     | Data Type     | Details                      |
| ----------------|:-------------:| ----------------------------:|
| id              | integer       | not null, primary key        |
| name            | string        | not null,  indexed           |
| created_at      | datetime      | not null                     |
| updated_at      | datetime      | not null                     |

## `playlists`

| Column Name     | Data Type     | Details                      |
| ----------------|:-------------:| ----------------------------:|
| id              | integer       | not null, primary key        |
| title           | string        | not null,  indexed           |
| user_id         | integer       | not null                     |
| created_at      | datetime      | not null                     |
| updated_at      | datetime      | not null                     |

## `playlist_songs`

| Column Name     | Data Type     | Details                      |
| ----------------|:-------------:| ----------------------------:|
| id              | integer       | not null, primary key        |
| playlist_id     | integer       | not null                     |
| song_id         | integer       | not null                     |
| created_at      | datetime      | not null                     |
| updated_at      | datetime      | not null                     |



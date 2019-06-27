## Users

| Column Name     | Data Type     | Details                      |
| ----------------|:-------------:| ----------------------------:|
| id              | integer       | not null, primary key        |
| username        | string        | not null, indexed, unique    |
| password_digest | string        | not null                     |
| session_token   | string        | not null                     |
| created_at      | datetime      | not null                     |
| updated_at      | datetime      | not null                     |


## Songs

| Column Name     | Data Type     | Details                      |
| ----------------|:-------------:| ----------------------------:|
| id              | integer       | not null, primary key        |
| title           | string        | not null,  indexed           |
| album_id        | integer       | not null                     |
| created_at      | datetime      | not null                     |
| updated_at      | datetime      | not null                     |


## Albums

| Column Name     | Data Type     | Details                      |
| ----------------|:-------------:| ----------------------------:|
| id              | integer       | not null, primary key        |
| title           | string        | not null,  indexed           |
| year            | integer       | not null                     |
| genre           | string        | not null                     |
| album_id        | integer       | not null                     |
| created_at      | datetime      | not null                     |
| updated_at      | datetime      | not null                     |


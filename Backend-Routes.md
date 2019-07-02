## HTML
* `GET /StaticPagesController#root`

## API Endpoints
### users
* `GET /api/users/:user_id` 
  * returns user information (saves, follows, liked playlists, artists, and albums)
* `POST /api/users` 
  * create user profile

### session
* `POST /api/session` 
  * login user
* `DELETE /api/session` 
  * logout user

### albums
* `GET /api/albums` 
  * album index
* `GET /api/albums/:album_id` 
  * returns individual album information

### songs
* `GET /api/songs/:song_id` 
  * returns individual song information

### playlists
* `GET /api/playlists` 
  * playlist index
* `POST /api/playlists` 
  * create new playlist
* `PATCH /api/playlists/:id`
  * update playlist
* `GET /api/playlists/:id`
  * returns individual playlist information

### artists
* `GET /api/artists` 
  * artist index
* `GET /api/artists/:artist_id` 
  * returns individual artist information

### likes
* `POST /api/users/:user_id/likes`
  * likes a playlist, artist, or song
* `DELETE /api/users/:user_id/likes`
  * unlike a playlist, artist, or song
### follows
* `POST /api/users/:user_id/follows`
  * follows a user or playlist
* `DELETE /api/users/:user_id/follows`
  * unfollow a user or playlist

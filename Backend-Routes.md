## HTML
* `GET /StaticPagesController#root`

## API Endpoints
### users
* `GET /api/users/:id` 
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
* `GET /api/albums/:id` 
  * returns individual album information

### songs
* `GET /api/songs/:id` 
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
* `GET /api/artists/:id` 
  * returns individual artist information

### genres
* `GET /api/genres`
  * genre index
* `GET /api/genres/:id`
  * returns individual genre information

### likes
* `POST /api/likes`
  * likes a playlist, artist, or song
* `DELETE /api/likes/:id`
  * unlike a playlist, artist, or song
### follows
* `POST /api/follows`
  * follows a user or playlist
* `DELETE /api/follows/:id`
  * unfollow a user or playlist

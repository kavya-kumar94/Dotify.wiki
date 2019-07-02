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
* `GET /api/albums/:albumId` 
  * returns individual album information

### songs
* `GET /api/songs/:songId` 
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
* `GET /api/artists/:artistId` 
  * returns individual artist information

### likes
* `POST /api/users/:user_id/likes`
* `DELETE /api/users/:user_id/likes`

### follows
* `POST /api/users/:user_id/follows`
* `DELETE /api/users/:user_id/follows`

## HTML
* `GET /StaticPagesController#root`

## API Endpoints
### users
* `GET /api/users` 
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
* `GET /api/songs` 
  * song index
* `GET /api/songs/:songId` 
  * returns individual song information

### playlists
* `GET /api/playlists` 
  * playlist index
* `POST /api/playlists` 
  * create new playlist
* `PATCH /api/playlists/:playlistId`
  * update playlist
* `GET /api/playlists/:playlistId`
  * returns individual playlist information

### artists
* `GET /api/artists` 
  * artist index
* `GET /api/artists/:artistId` 
  * returns individual artist information
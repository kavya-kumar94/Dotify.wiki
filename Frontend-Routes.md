Components:
* `Root`
   * `App`
   *  `NavBar`
   *  (main components)
   *  `Footer`

The following routes, defined in `App` will render the main components
* `/`
  * Splash
* `/login`
  * SessionForm
* `/signup`
  * SessionForm
* `/browse/featured`
  * `PlaylistIndex`
    * `PlaylistIndexItem`
* `/browse/genres`
  * `GenreIndex`
    * `GenreIndexItem`
* `/browse/artists`
  * `ArtistIndex`
    * `ArtistIndexItem`
* `/library/playlists`
  * `PlaylistLiked`
    * `PlaylistLikedItem`
* `/library/albums`
  * `AlbumLiked`
    * `AlbumLikedItem`
* `/library/artists`
  * `ArtistLiked`
    * `ArtistLikedItem`
* `/library/songs`
  * `SongLiked`
    * `SongLikedItem`
    * `PlaylistForm`
* `/playlists/:playlistId`
  * `PlaylistShow`
* `/albums/:albumId`
  * `AlbumShow`
* `/artist/:artistId`
  * `ArtistShow`
* `/tracks/:trackId`
  * `TrackShow`
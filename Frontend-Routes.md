Components:
* `Root`
   * `App`
   *  `NavBar`
   *  (main components)
   *  `Music Player`

The following routes, defined in `App` will render the main components
## `general`
* `/`
  * Splash
* `/login`
  * SessionForm
* `/signup`
  * SessionForm

## `users`
* `/users/:userId`
  * `UserShow` 
  * `UserIndex`

## `browse`
* `/browse/featured`
  * `PlaylistIndex`
    * `PlaylistIndexItem`
* `/browse/genres`
  * `GenreIndex`
    * `GenreIndexItem`
* `/browse/artists`
  * `ArtistIndex`
    * `ArtistIndexItem`

## `library`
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

## `playlists`
* `/playlists/:playlistId`
  * `PlaylistShow`

## `albums`
* `/albums/:albumId`
  * `AlbumShow`

## `artists`
* `/artist/:artistId`
  * `ArtistShow`

## `songs`
* `/songs/:songId`
  * `SongShow`

## `search`
* `/search/`
  * search component
* `/search/input`
  * search display component
      * SongIndex
      * AlbumIndex
      * ArtistIndex
      * PlaylistIndex
      * UserIndex
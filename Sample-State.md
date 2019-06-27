```javascript
{
   entities {
      users: {
        1: {
          id: 1,
          username: "pam",
          email: "pamlovesjim@gmail.com",
          user_follows: [2,3]
          },
        2: {
          id: 2,
          username: "michael",
          email: "thatswhatshesaid@gmail.com",
          user_follows: [3]
          },
        3: {
          id: 3,
          username: "dwight",
          email: "dundermifflinboy@gmail.com"
          user_follows: [1,2]
          }
      },
      songs: {
        1: {
         id: 1,
         title: "Hotel California",
         album_id: 1,
         song_likes: [1,2]
         },
        2: {
         id: 2,
         title: "The Big Bang",
         album_id: 2,
         song_likes: [1,2]
         },
        3: {
         id: 3,
         title: "Adorn",
         album_id: 3,
         song_likes: [2,3]
         }
      },
      artists: {
        1: {
         id: 1,
         name: "The Eagles",
         artist_likes: [1,2]
         },
        2: {
         id: 2,
         name: "Rock Mafia",
         artist_likes: [1,2]
         },
        3: {
         id: 3,
         name: "Miguel",
         artist_likes: [2,3]
         }
       },
      albums: {
        1: {
         id: 1,
         name: "Hotel California",
         year: 1976,
         genre: "classic",
         artist_id: 1,
         album_likes: [1,2]
         },
        2: {
         id: 2,
         name: "Rock Mafia",
         year: 2010,
         genre: "rock",
         artist_id: 2,
         album_likes: [2,3]
         },
        3: {
         id: 3,
         name: "Kaleidoscope Dream",
         year: 2012,
         genre: "R&B",
         artist_id: 3,
         album_likes: [1,3]
         }
       },
      playlists: {
        1: {
         id: 1,
         title: "Classics",
         user_id: 1,
         playlist_follows: [2,3],
         playlist_song_ids: [1, 5, 8]
         },
        2: {
         id: 2,
         title: "Rock",
         user_id: 2,
         playlist_follows: [1,3],
         playlist_song_ids: [2, 6, 9]
         },
        3: {
         id: 3,
         title: "Groovy Tunes",
         user_id: 3,
         playlist_follows: [1,2],
         playlist_song_ids: [3, 7, 10]
         }
       },

    ui: {
       current_song: 3,
       loading: true/false
     },
    
   errors: {
       login: "Incorrect username or password, please try again." ,
       playlist: "Playlist must have a title" ,
       playlist: "This song has already been added to this playlist."
   },

  session: {
       current_user: 2
   }

}
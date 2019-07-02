```javascript
{
    entities {
        users: {
            1: {
                id: 1,
                username: "pam",
                email: "pamlovesjim@gmail.com"
            },
            2: {
                id: 2,
                username: "michael",
                email: "thatswhatshesaid@gmail.com"
            },
            3: {
                id: 3,
                username: "dwight",
                email: "dundermifflinboy@gmail.com"
            }
        },
        songs: {
            1: {
                id: 1,
                title: "Hotel California",
                albumId: 1
            },
            2: {
                id: 2,
                title: "The Big Bang",
                albumId: 2
            },
            3: {
                id: 3,
                title: "Adorn",
                albumId: 3
            }
        },
        artists: {
            1: {
                id: 1,
                name: "The Eagles"
            },
            2: {
                id: 2,
                name: "Rock Mafia"
            },
            3: {
                id: 3,
                name: "Miguel"
            }
        },
        albums: {
            1: {
                id: 1,
                name: "Hotel California",
                year: 1976,
                genreId: 1,
                artistId: 1
            },
            2: {
                id: 2,
                name: "Rock Mafia",
                year: 2010,
                genreId: 3,
                artistId: 2
            },
            3: {
                id: 3,
                name: "Kaleidoscope Dream",
                year: 2012,
                genreId: 2,
                artistId: 3
            }
        },
        playlists: {
            1: {
                id: 1,
                title: "Classics",
                userId: 1
            },
            2: {
                id: 2,
                title: "Rock",
                userId: 2
            },
            3: {
                id: 3,
                title: "Groovy Tunes",
                userId: 3
            }
        },
        playlistSongs: {
            1: {
                id: 1,
                playlistId: 2
                songId: 3
            }
            2: {
                id: 2,
                playlistId: 1
                songId: 2
            }
            3: {
                id: 3,
                playlistId: 3
                songId: 6
            }
        },
        userFollows: {
            1: {
                id: 1
                followerId: 2
                followeeId: 3
            }
            2: {
                id: 2
                followerId: 1
                followeeId: 2
            }
            3: {
                id: 3
                followerId: 3
                followeeId: 1
            }
        },
        playlistFollows: {
            1: {
                id: 1
                playlistId: 1
                followerId: 2
            }
            2: {
                id: 2
                playlistId: 2
                followerId: 3
            }
            3: {
                id: 3
                playlistId: 3
                followerId: 1
            }
        },
        albumLikes: {
            1: {
                id: 1
                albumId: 2
                userId: 3
            }
            2: {
                id: 2
                albumId: 3
                userId: 2
            }
            3: {
                id: 3
                albumId: 1
                userId: 1
            }
        }, 
        artistLikes: {
            1: {
                id: 1
                artistId: 2
                userId: 2
            }
            2: {
                id: 2
                artistId: 3
                userId: 3
            }
            3: {
                id: 3
                artistId: 1
                userId: 1
            }
        },
        songLikes: {
            1: {
                id: 1
                songId: 3
                userId: 1
            }
            2: {
                id: 2
                songId: 4
                userId: 2
            }
            3: {
                id: 3
                songId: 5
                userId: 3
            }
        },
    ui: {
       currentSong: 3,
       loading: true/false
     },
    errors: {
       login: "Incorrect username or password, please try again." ,
       playlist: ["Playlist must have a title" , "This song has already been added to this playlist."]
    },
    session: {
       currentUser: 2
    }
}
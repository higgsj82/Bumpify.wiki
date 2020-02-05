```javascript
{ 
    entities: {
        users: {
            1: {
                id: 1,
                email: 'jhiggs@appacademy.io',
                preferred_name: 'Jay Higgs'
            },
            2: {
                id: 4,
                email: 'khr@gmail.com'
                preferred_name: 'Kelsey Roa'
            },
            3: {
                id: 3,
                email: 'bosslady523@gmail.com'
                preferred_name: 'Viv Cross'
            },
            4: {
                id: 4,
                email: 'cscully87@gmail.com'
                preferred_name: 'Ciara Scully'
            }
        },
        artists: {
            35: {
                id: 35,
                artist_name: 'Lizzo',
                albumIds: [683],
                songIds: [728, 963, 4293]
            },
            128: {
                id: 128,
                artist_name: 'Beyoncé',
                albumIds: [28, 301],
                songIds: [249, 68, 18, 26]
            },
            96: {
                id: 96,
                artist_name: 'Frank Ocean',
                albumIds: [508],
                songIds: [533, 2045]
            }
        },
        albums: {
            301: {
                id: 301,
                album_name: 'Lemonade'
                artworkUrl: 'www.slayallday.com/711',
                artistId: 128,
                songIds: [249, 68]
            },
            28: {
                id: 28,
                album_name: 'BDay',
                artworkUrl: 'www.slayallday.com/09041981',
                artistId: 128,
                songIds: [18, 26]
            },
            683: {
                id: 683,
                album_name: 'Cuz I Love You',
                artworkUrl: 'www.lizzobeeating.com/123456',
                artistId: 35,
                songIds: [728, 963, 4293],
            },
            508: {
                id: 508,
                album_name: 'channel ORANGE',
                artworkUrl: 'outmag.com/8234765',
                artistId: 96,
                songIds: [533, 2045]
            }
        },
        songs: {
            728: { 
                id: 728,
                title: 'Juice', 
                audioUrl: 'www.music.com/974394', 
                albumId: 683,
                artistId: 35
            },
            249: {
                id: 249,
                title: 'Formation',
                audioUrl: 'www.music.com/974374',
                albumId: 301,
                artistId: 128
            },
            963: {
                id: 963,
                title: 'Tempo',
                audioUrl: 'www.music.com/294385',
                albumId: 683,
                artistId: 35
            },
            533: { 
                id: 533,
                title: 'Thinkin Bout You', 
                audioUrl: 'www.music.com/438734', 
                albumId: 508,
                artistId: 96
            },
            2045: {
                id: 2045,
                title: 'Super Rich Kids',
                audioUrl: 'www.music.com/423294',
                albumId: 508,
                artistId: 96
            },
            68: {
                id: 68,
                title: 'Hold Up',
                audioUrl: 'www.music.com/9012894',
                albumId: 301,
                artistId: 128
            },
            18: { 
                id: 18,
                title: 'Deja Vu', 
                audioUrl: 'www.music.com/728364', 
                albumId: 28,
                artistId: 128
            },
            26: {
                id: 26,
                title: 'Kitty Kat',
                audioUrl: 'www.audio.com/222',
                albumId: 28,
                artistId: 128
            },
            4293: {
                id: 4293,
                title: 'Cuz I Love You',
                audioUrl: 'www.audio.com/333',
                albumId: 683,
                artistId: 35
            }
        },
        playlists: {
            23: {
                id: 23,
                name: 'This is Beyoncé',
                userId: 1
            },
            111: {
                id: 111,
                name: 'Gym Joints',
                userId: 2
            },
            537: {
                id: 537,
                name: 'Slow Jamz',
                userId: 3
            },
            823: {
                id: 823,
                name: 'Liked Songs',
                userId: 4
            }
        },
        playlistSongs: {
            1: {
                id: 1,
                playlistId: 23,
                songId: 249
            },
            2: {
                id: 2,
                playlistId: 23,
                songId: 68
            },
            3: {
                id: 3,
                playlistId: 23,
                songId: 18
            },
            4: {
                id: 4,
                playlistId: 23,
                songId: 26
            },
            5: {
                id: 5,
                playlistId: 111,
                songId: 533
            },
            6: {
                id: 6,
                playlistId: 111,
                songId: 2045
            },
            7: {
                id: 7,
                playlistId: 111,
                songId: 728
            },
            8: {
                id: 8,
                playlistId: 111,
                songId: 963
            },
            9: {
                id: 9,
                playlistId: 111,
                songId: 4293
            },
            10: {
                id: 10,
                playlistId: 537,
                songId: 26
            },
            11: {
                id: 11,
                playlistId: 537,
                songId: 533
            },
            12: {
                id: 12,
                playlistId: 823,
                songId: 963
            },
            13: {
                id: 13,
                playlistId: 823,
                songId: 2045
            },
            14: {
                id: 14,
                playlistId: 823,
                songId: 68
            }
        },
        ui: {
            loading: true/false
        },
        errors: {
            login: ["Incorrect username/password combination"],
            chirpForm: ["Chirp body cannot be blank"],
        },
        session: { currentUserId: 25 }
    }
} 

```
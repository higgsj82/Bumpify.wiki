# Frontend Routes
|  Route          |  Contents                             |
|:---------------:|:-------------------------------------:|
|  /              |  home page                            |
|  /signup        |  new user form                        |
|  /login         |  returning user form                  |
|  /playlists     |  current users playlist index page    |
|  /playlists/:id |  playlist show page                   |
|  /discover      |  album, artist, playlist, index page  |
|  /artist/:id    |  artist show page                     |
|  /album/:id     |  album show page                      |
|                 |                                       |
# Backend Routes
### Users
| Route                 | Purpose           |
|-----------------------|-------------------|
| POST /api/users       | creating new user |
| PATCH /api/users/:id  | editing user info |
| DELETE /api/users/:id | delete account    |
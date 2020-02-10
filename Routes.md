# Frontend Routes
| Route                 | Contents                            |
|-----------------------|-------------------------------------|
| /                     | home page                           |
| /signup               | new user form                       |
| /login                | returning user form                 |
| /playlists            | current users playlist index page   |
| /playlists/:id        | playlist show page                  |
| /discover             | album, artist, playlist, index page |
| /artist/:id           | artist show page                    |
| /artist/:id/album/:id | album show page                     |
| /search               | search bar                          |
| /search/results       | search results index                |

# Backend Routes
### Users
| Route                 | Purpose           |
|-----------------------|-------------------|
| GET /api/users/:id    | user show page    |
| POST /api/users       | creating new user |
| PATCH /api/users/:id  | editing user info |
| DELETE /api/users/:id | delete account    |
### Session
| Route                | Purpose |
|----------------------|---------|
| POST /api/session    | login   |
| DESTROY /api/session | logout  |
### Artists
| Route               | Purpose          |
|---------------------|------------------|
| GET /api/artist/:id | artist show page |
### Albums
| Route                         | Purpose         |
|-------------------------------|-----------------|
| GET /api/artist/:id/album/:id | album show page |
### Likes
| Route                                 | Purpose                 |
|---------------------------------------|-------------------------|
| POST /api/users/:id/:likeable-type    | like an album or song   |
| DESTROY /api/users/:id/:likeable-type | unlike an album or song |
### Follows
| Route                                   | Purpose                              |
|-----------------------------------------|--------------------------------------|
| POST /api/users/:id/:followable-type    | follow a user, playlist, or artist   |
| DESTROY /api/users/:id/:followable-type | unfollow a user, playlist, or artist |
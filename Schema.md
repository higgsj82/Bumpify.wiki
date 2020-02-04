# Bumpify Schema
Bumpify is where music lovers come alive! Users can follow artists, playlists, and other music gurus. Listeners can cultivate playlists with their favorite songs and albums. Simply liking a song will add that song to the users 'Liked Songs' playlist.

## Users Table
|   column_name   | datatype |       details       |
|:---------------:|:--------:|:-------------------:|
| id              | integer  | primary key         |
| email           | string   | not null, unique    |
| preferred_name  | string   | not null            |
| DOB             | date     | not null            |
| gender          | string   | not null            |
| password_digest | string   | not null, encrypted |
| session_token   | string   | not null, unique    |
| created_at      | datetime | not null            |
| updated_at      | datetime | not null            |

## Artists Table
| column_name | datatype |      details      |
|:-----------:|:--------:|:-----------------:|
| id          | integer  | primary key       |
| artist_name | string   | not null, indexed |
| bio         | text     |                   |
| created_at  | datetime | not null          |
| updated_at  | datetime | not null          |

## Albums Table
| column_name | datatype |        details        |
|:-----------:|:--------:|:---------------------:|
| id          | integer  | primary key           |
| album_name  | string   | not null, indexed     |
| artist_id   | integer  | not null, foreign key |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |

## Songs Table
| column_name | datatype |        details        |
|:-----------:|:--------:|:---------------------:|
| id          | integer  | primary key           |
| song_name   | string   | not null, indexed     |
| album_id    | integer  | not null, foreign key |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |


## Playlists Table
| column_name | datatype |        details        |
|:-----------:|:--------:|:---------------------:|
| id          | integer  | primary key           |
| name        | string   | not null, indexed     |
| user_id     | integer  | not null, foreign key |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |


## Playlist Songs
| column_name | datatype |        details        |
|:-----------:|:--------:|:---------------------:|
| id          | integer  | primary key           |
| playlist_id | string   | not null, foreign key |
| song_id     | integer  | not null, foreign key |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |
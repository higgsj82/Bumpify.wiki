# Bumpify Schema
Bumpify is where music lovers come alive! Users can follow artists, playlists, and other music gurus. Listeners can cultivate playlists with their favorite songs and albums. Simply liking a song will add that song to the users 'Liked Songs' playlist.

## Users Table
|   Column Name   | Datatype |      Specifics      |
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
```ruby
has_many :playlists
has_many :follows, :as => :followable
```
## Artists Table
| Column name | Datatype |     Specifics     |
|:-----------:|:--------:|:-----------------:|
| id          | integer  | primary key       |
| artist_name | string   | not null, indexed |
| bio         | text     |                   |
| created_at  | datetime | not null          |
| updated_at  | datetime | not null          |
```ruby
has_many :albums
has_many :songs
has_many :follows, :as => :followable
```
## Albums Table
| Column Name | Datatype |       Specifics       |
|:-----------:|:--------:|:---------------------:|
| id          | integer  | primary key           |
| album_name  | string   | not null, indexed     |
| artist_id   | integer  | not null, foreign key |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |
```ruby
belongs_to :artist
has_many :likes, as: => likeable
```
## Songs Table
| Column Name | Datatype |       Specifics       |
|:-----------:|:--------:|:---------------------:|
| id          | integer  | primary key           |
| song_name   | string   | not null, indexed     |
| album_id    | string   | foreign key           |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |
```ruby
belongs_to :artist
has_many :likes, as: => likeable
```
## Playlists Table
| Column Name | Datatype |      Specifics        |
|:-----------:|:--------:|:---------------------:|
| id          | integer  | primary key           |
| name        | string   | not null, indexed     |
| user_id     | integer  | not null, foreign key |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |
```ruby
has_many :songs
has_many :follows, :as => :followable
```
## Playlist Songs Table (Joins)
| Column Name | Datatype |       Specifics       |
|:-----------:|:--------:|:---------------------:|
| id          | integer  | primary key           |
| playlist_id | string   | not null, foreign key |
| song_id     | integer  | not null, foreign key |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |
```ruby
belongs_to :playlist
```
## Likes Table (Polymorphic)
|  Column Name  | Datatype |       Specifics       |
|:-------------:|:--------:|:---------------------:|
| id            | integer  | primary key           |
| user_id       | integer  | not null, foreign key |
| likeable_id   | integer  | not null, foreign key |
| likeable_type | string   | not null              |
| created_at    | datetime | not null              |
| updated_at    | datetime | not null              |
```ruby
belongs_to :likeable, :polymorphic => true
```
## Follows Table (Polymorphic)
|   Column Name   | Datatype |       Specifics       |
|:---------------:|:--------:|:---------------------:|
| id              | integer  | primary key           |
| user_id         | integer  | not null, foreign key |
| followable_id   | integer  | not null, foreign key |
| followable_type | string   | not null              |
| created_at      | datetime | not null              |
| updated_at      | datetime | not null              |
```ruby
belongs_to :followable, :polymorphic => true
```
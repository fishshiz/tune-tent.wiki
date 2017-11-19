# DB Schema

## Users

| column name     | data type     | Details                   |
| --------------- |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| username        | string        | not null, indexed         |
| img_url         | string        | not null                  |
| bio             | text          | optional                  |
| genre           | string        | optional                  |
| facebook link   | string        | optional                  |
| twitter link    | string        | optional                  |
| soundcloud link | string        | optional                  |
| web link        | string        | optional                  |
| password digest | string        | not null                  |
| session token   | string        | not null, indexed, unique |
| create at       | datetime      | not null                  |
| updated at      | datetime      | not null                  |

---

## Albums


| column name     | data type     | Details                   |
| --------------- |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| user_id         | integer       | not null, indexed, foreign key  |
| img_url         | string        | not null                  |
| title           | string        | not null                  |
| bio             | text          | optional                  |
| genre           | string        | optional                  |
| create at       | datetime      | not null                  |
| updated at      | datetime      | not null                  |

---

## Tracks


| column name     | data type     | Details                   |
| --------------- |:-------------:| -------------------------:|
| id              | integer       | not null, primary key     |
| album_id        | integer       | not null, indexed, foreign key  |
| title           | string        | not null                  |
| audio_file_url  | string        | not null                  |
| create at       | datetime      | not null                  |
| updated at      | datetime      | not null                  |
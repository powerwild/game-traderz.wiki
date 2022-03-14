![Untitled](https://user-images.githubusercontent.com/92146309/158249891-1e2c0d0a-d324-4b24-970c-e8f459dc59ea.png)


# Users
| column name    | data type      |  details         |
|----------------|----------------|------------------|
| id             | integer        | not null, PK     |
| username       | string(25)     | not null, unique |
| email          | string(255)    | not null, unique |
| hashed_password| binary string  | not null         |
| created_at     | datetime       | not null         |


# Games
| column name    | data type      |  details         |
|----------------|----------------|------------------|
| id             | integer        | not null, PK     |
| title          | string         | not null         |
| image_url      | string         | not null         |
| description    | string         | not null         |
| user_id        | integer        | not null, FK(user)|
| copies         | integer        | not null         |
| copies_avail   | integer        | not null         |
| createdAt      | datetime       | not null         |
| updatedAt      | datetime       | not null         |


# Trades
| column name    | data type      |  details         |
|----------------|----------------|------------------|
| id             | integer        | not null, PK     |
| req_id         | integer        | not null, FK(user)|
| rec_id         | integer        | not null, FK(user)|
| req_game_id    | integer        | not null, FK(game)|
| rec_game_id    | integer        | not null, FK(game)|
| status         | string         | not null         |
| req_returned   | boolean        | not null         |
| rec_returned   | boolean        | not null         |
| created_at     | datetime       | not null         |
| updatedAt      | datetime       | not null         |
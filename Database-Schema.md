![Untitled (3)](https://user-images.githubusercontent.com/92146309/160013782-2af3e154-91da-4881-bf02-e9462d2c748f.png)


# Users
| column name    | data type      |  details         |
|----------------|----------------|------------------|
| id             | integer        | not null, PK     |
| username       | string         | not null, unique |
| email          | string         | not null, unique |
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
| console        | string         | not null         |
| genre          | string         | not null         |
| copies_avail   | integer        | not null         |
| createdAt      | datetime       | not null         |
| updatedAt      | datetime       | not null         |

# Reviews
| column name    | data type      |  details         |
|----------------|----------------|------------------|
| id             | integer        | not null, PK     |
| userId         | integer        | not null, FK(users)
| gamerId        | integer        | not null, FK(users)
| review         | string         | not null         |



# Trades
| column name    | data type      |  details         |
|----------------|----------------|------------------|
| id             | integer        | not null, PK     |
| req_id         | integer        | not null, FK(user)|
| rec_id         | integer        | FK(user)         |
| req_game_id    | integer        | not null, FK(game)|
| rec_game_id    | integer        | FK(game)         |
| status         | string         | not null         |
| req_returned   | boolean        | default: False   |
| rec_returned   | boolean        | default: False   |
| created_at     | datetime       | not null         |
| updatedAt      | datetime       | not null         |
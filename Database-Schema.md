![Database Schema Diagram](https://cdn.discordapp.com/attachments/907133739128217621/907613140106240010/unknown.png)
| users          |           |
|----------------|-----------|
| id             | integer   |
| email          | varchar   |
| hashedPassword | varchar   |
| createdAt      | timestamp |
| updatedAt      | timestamp |

| food          |           |
|---------------|-----------|
| id            | integer   |
| user_id       | integer   |
| restaurant_id | integer   |
| name          | varchar   |
| imageUrl      | varchar   |
| description   | text      |
| createdAt     | timestamp |
| updatedAt     | timestamp |

| restaurants |           |
|-------------|-----------|
| id          | integer   |
| user_id     | integer   |
| title       | varchar   |
| address     | varchar   |
| city        | varchar   |
| state       | varchar   |
| zipCode     | varchar   |
| country     | varchar   |
| lat         | decimal   |
| lng         | decimal   |
| createdAt   | timestamp |
| updatedAt   | timestamp |

| checkin   |           |
|-----------|-----------|
| id        | integer   |
| user_id   | integer   |
| food_id   | integer   |
| comment   | text      |
| createdAt | timestamp |
| updatedAt | timestamp |

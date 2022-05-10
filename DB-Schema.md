![image](https://user-images.githubusercontent.com/89172742/167684395-0e991015-a87b-4c6d-a861-46ab1ab84b12.png)

[Database Schema](https://dbdiagram.io/d/627998a17f945876b6e5f7e9)

# **Database Schema**

## `User`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| firstname       | string    | not null, unique          |
| lastname        | string    | not null                  |
| password        | string    | not null                  |
| is_driver       | boolean   | not null                  |
| is_available    | boolean   | not null                  |

## `Booking`

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| date           | datetime  | not null              |
| price          | decimal   | not null              |
| user_id        | integer   | not null              |
| origin_id      | integer   | not null              |
| destination_id | integer   | not null              |

* `user_id` references `User` table
* `origin_id` references `Marker` table
* `destination_id` references `Marker` table


## `Review`

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| content          | text      | not null              |
| rating           | integer   | not null              |
| is_driver_review | integer   | not null, foreign key |
| user_id          | integer   | not null, foreign key |

* `user_id` references `Users` table


## `Marker`

| column name   | data type | details                                     |
|---------------|-----------|---------------------------------------------|
| name          | string    | not null                                    |
| color         | string    | not null                                    |
| address       | string    | not null                                    |
| city          | string    | not null                                    |
| state         | string    | not null                                    |
| lat           | numeric   | not null                                    |
| lng           | numeric   | not null                                    |

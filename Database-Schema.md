## users

___

| Column           | Data Type |  Details                   |
|------------------|-----------|----------------------------|
| id               | integer   | not null, primary key      |
| username         | string    | not null, indexed, unique  |
| email            | string    | not null, indexed, unique  |
| password_digest  | string    | not null                   |
| session_token    | string    | not null, indexed, unique  |
| created_at       | datetime  | not null                   |
| updated_at       | datetime  | not null                   |

+ index on `username`, `unique: true`
+ index on `email`, `unique: true`
+ index on `session_token`, `unique: true`

## shoes


| Column          | Data Type |  Details                   |
|-----------------|-----------|----------------------------|
| id              | integer   | not null, primary key      |
| name            | string    | not null, indexed, unique  |
| brand           | string    | not null, indexed, unique  |
| description     | body      | not null                   |
| release_date    | date      | not null                   |
| sku             | string    | not null, indexed, unique  |
| upper_material  | string    | not null, indexed          |
| main_color      | string    | not null, indexed          |
| colorway        | string    | not null                   |
| designer        | string    | not null, indexed          |
| silhouette      | string    | not null, indexed          |
| technology      | string    | not null, indexed          |
| nickname        | string    | not null, indexed, unique  |
| category        | string    | not null, indexed          |
| created_at      | datetime  | not null                   |
| updated_at      | datetime  | not null                   |

+ index on `name`, `unique: true`
+ index on `brand`, `unique: true`
+ index on `sku`, `unique: true`

## cart


| Column      | Data Type |  Details                      |
|-------------|-----------|-------------------------------|
| id          | integer   | not null, primary key         |
| user_id     | integer   | not null, foreign key, unique |
| list_id     | integer   | not null, foreign key, unique |
| created_at  | datetime  | not null                      |
| updated_at  | datetime  | not null                      |

+ `user_id` references `users`
+ `list_id` references `product list`

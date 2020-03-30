# Schema

## User
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| img_url         | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `username, email, session_token, unique: true`

## Business
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| address     | string    | not null, indexed     |
| city        | string    | not null, indexed     |
| state       | string    | not null, indexed     |
| zipcode     | string    | not null, indexed     |
| phone       | string    |                       |
| url         | string    | not null              |
| img_url     | string    | not null              |
| latitude    | float     |                       |
| longitude   | float     |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## Review
| column name | data type | details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| body        | string    | not null                |
| author_id   | integer   | not null                |
| business_id | integer   | not null                |
| rating      | integer   | not null                |
| created_at  | datetime  | not null                |
| updated_at  | datetime  | not null                |

validates `:author_id, uniqueness: { scope: :business_id }`

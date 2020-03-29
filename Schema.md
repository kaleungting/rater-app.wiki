# Schema

## User
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| photo_id        | integer   | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `username, email, session_token, unique: true`

## Business
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| id            | integer   | not null, primary key     |
| business_name | string    | not null, indexed, unique |
| address       | string    | not null, unique          |
| ratings       | integer   |                           |
| phone_number  | string    | not null, indexed, unique |
| cuisine_type  | string    | not null                  |
| opening_hours | string    | not null                  |
| price_range   | string    | not null                  |

index on business_name, address, phone_number, unique: true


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

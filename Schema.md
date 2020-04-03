# Schema

## users
| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| first_name      | string    | not null                  |
| last_name       | string    | not null                  |
| zip_code        | string    | not null                  |
| birthday        | datetime  |                           |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on `username, email, session_token, unique: true`

## businesses
| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| address     | string    | not null              |
| city        | string    | not null              |
| state       | string    | not null              |
| zipcode     | string    | not null, indexed     |
| phone       | string    |                       |
| price_range | string    |                       |
| opening_hours | string    |                       |
| url         | string    | not null              |
| latitude    | float     |                       |
| longitude   | float     |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |


## reviews
| column_name | data_type | details                 |
|-------------|-----------|-------------------------|
| id          | integer   | not null, primary key   |
| body        | string    | not null                |
| author_id   | integer   | not null, indexed       |
| business_id | integer   | not null, indexed       |
| rating      | integer   | not null                |
| created_at  | datetime  | not null                |
| updated_at  | datetime  | not null                |

validates `:author_id, uniqueness: { scope: :business_id }`

## categories
| column_name   | data_type | details                 |
|---------------|-----------|-------------------------|
| id            | integer   | not null, primary key   |
| category_name | string    | not null                |

## business_categories
| column_name   | data_type | details                 |
|---------------|-----------|-------------------------|
| id            | integer   | not null, primary key   |
| category_id   | integer   | not null, indexed       |
| business_id   | integer   | not null, indexed       |
## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
| Request   | Path             | Details                                         |
|-----------|------------------|-------------------------------------------------|
| `GET`     | `/api/users/:user_id` | Returns information of the user with matching id |
| `POST`    | `/api/users`     | Creates a new user account                         |
### `session`
| Request | Path | Details |
|---------|--------------|-------------------------|
| `POST` | `/api/session` | Log-in to user account |
| `DELETE` | `/api/session` | Log-out of user account |

### `businesses`
| Request | Path | Details |
|---------|---------------------|--------------------------------------------------|
| `GET` | `/api/businesses` | Returns all businesses with match specifications |
| `GET` | `/api/businesses/:business_id` | Returns a business page with matching id |
### `reviews`
| Request | Path | Details |
|---------|------------------------------------|-------------------------------------|
| `GET` | `/api/businesses/:business_id/reviews` | Returns all reviews of a business |
| `POST` | `/api/businesses/:business_id/reviews` | Creates a new review for a business |
| `PATCH` | `/api/reviews/:review_id` | Updates review with matching id |
| `DELETE` | `/api/reviews/:review_id` | Deletes review with matching id |
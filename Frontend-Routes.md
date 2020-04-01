Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

| Path                      | Component     | Details                   |
|---------------------------|---------------|---------------------------|
| `/`                       | Splash        | Splash page               |
| `/login`                  | SessionForm   | Form for logging in       |
| `/signup`                 | SessionForm   | Form for signing up       |
| `/users/:userId`          | UserShow      | User's show page          |
| `/businesses`             | BusinessIndex | Page of all businesses    |
| `/businesses/:businessId` | BusinessShow  | Business' show page       |
| `/reviews/new`            | ReviewForm    | Form for writing a review |
| `/reviews/:reviewId`      | ReviewShow    | Review's show page        |
| `/reviews/:reviewId/edit` | ReviewForm    | Form for editing a review |
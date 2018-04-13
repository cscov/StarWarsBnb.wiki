### HTML
* `GET / StaticPagesController#root`
---

## API Endpoints
### Users
*  `POST api/users` sign up
* **Bookings**
  * `GET api/users/:id/bookings` displays a list of trips a user has booked
  * `GET api/users/:id/bookings/:id` displays a booking for an authenticated user
  * `PATCH api/users/:id/bookings/:id` allows an authenticated user to make changes to a specific booking
  * `EDIT api/users/:id/bookings/:id/edit` allows an authenticated user to make changes to a specific booking
  * `DELETE api/users/:id/bookings/:id` cancel a booking

### Session
* `POST api/session` log in
* `DELETE api/session` log out

### Spots
* `GET api/spots` renders the list of all spots
* `GET api/spots/:id` displays a specific spot
  * **Reviews** (nested under Spots - show)
    * `GET api/spots/:id/reviews` displays a list of all reviews for a specific spot
  * **Bookings** - `POST api/spots/:id/bookings` creates a booking for a specific spot

### Search
* `GET api/search` display search results

---

## Front-End Routes
* `/` splash page
* `/signup`
* `/login`
* `/rooms` display all spots
* `/rooms/:id` spot show
* `/rooms/:id/reviews` display reviews for a spot
* `trips/:id` display booking
* `trips/:id/edit` edit a booking
* `/search` search results

### HTML
* `GET / StaticPagesController#root`
---

## API Endpoints
### Users
*  `POST api/users` sign up

### Session
* `POST api/session` log in
* `DELETE api/session` log out

### Spots
* `GET api/spots` renders the list of all spots
* `GET api/spots/:id` displays a specific spot
  * **Reviews** (nested under Spots - show)
    * `GET api/spots/:id/reviews` displays a list of all reviews for a specific spot
  * **Bookings** - `POST api/spots/:id/bookings` creates a booking for a specific spot

### Bookings
* `GET api/bookings/:id` displays a booking for an authenticated user
* `POST api/bookings` add a booking
* `PATCH api/bookings/:id` allows an authenticated user to make changes to a specific booking
* `DELETE api/bookings:id` cancel a booking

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

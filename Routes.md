## Back-End Routes
### Users
* Create `api/users`

### Session
* Create `api/session`
* New `api/session/new`
* Destroy `api/session`

### Spots
* Index `api/spots`
* Show `api/spots/:id`
  * **Reviews** (nested under Spots - show)
    * Show `api/spots/:id/reviews`
  * **Bookings** - Create `api/spots/:id/bookings`

### Bookings
* Show `api/bookings/:id`
* Edit `api/bookings:id/edit`
* Update `api/bookings/:id`
* Destroy `api/bookings`

### Search
* Show `api/search`

### Root
* static page -   `/`

---

## Front-End Routes
### Users
* Create `/signup`

### Session
* New `/login`

### Spots
* Index `starwarsbnb.com/`
* Show `/rooms/:id`
  * **Reviews** (nested under Spots - show)
    * Show `/rooms/:id/reviews`


### Bookings
* Show `trips/:id`
* Edit `trips/:id/edit`

### Search
* Show `/search`

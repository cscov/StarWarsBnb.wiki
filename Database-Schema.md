[< Home](https://github.com/cscov/StarWarsBnb/wiki)
***

## users
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| :-----:|
| `id`      | integer | primary key, not null |
| `email_address` | string | not null, unique |
| `password_digest` | string | not null, unique |
| `session_token` | string | not null, unique |
| `first_name` | string | not null |
| `planet` | string | not null |
| `verified` | boolean | not null, default: false |
| `bio` | text | not null |
| `avatar` | string | not null |
| `phone_number` | string | not null, unique |
| `superhost` | boolean | not null, default: false |

### Associations
* Can have many `trips` through the `bookings` foreign key `traveler_id`
* Can have many `reviews`
* Can have many `spots`
* Can have many `bookings` through the `spot` they host

### Indices
* `id`
* `email_address`
* `session_token`
***
## spots
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| :-----:|
| `id`      | integer | primary key, not null |
| `host_id` | integer | foreign key, not null |
| `rental_type` | string | not null |
| `title` | string | not null |
| `planet` | string | not null |
| `num_guests` | integer | not null |
| `num_bedrooms` | integer | not null |
| `num_baths` | integer | not null |
| `num_beds` | integer | not null |
| `daily_rate`| integer | not null |
| `description` | text | not null |
| `basic_amenity_category` | boolean | not null, default: false  |
| `wifi` | boolean |not null, default: false |
| `indoor_fireplace` | boolean | not null, default: false |
| `TV` | boolean |not null, default: false  |
| `iron` | boolean | not null, default: false |
| `essentials` | boolean | not null, default: false |
| `heating` | boolean |not null, default: false  |
| `air_conditioning` | boolean |not null, default: false  |
| `hot_water` | boolean | not null, default: false |
| `facilities_amenity_category` | boolean |not null, default: false  |
| `parking` | boolean |not null, default: false  |
| `hot_tub` | boolean | not null, default: false |
| `dining_amenity_category` | boolean | not null, default: false |
| `kitchen` | boolean | not null, default: false |
| `guest_access_amenity_category` | boolean | not null, default: false |
| `lockbox` | boolean | not null, default: false |
| `bed_bath_amenity_category` | boolean | not null, default: false |
| `hangers` | boolean |not null, default: false  |
| `hair_dryer` | boolean | not null, default: false |
| `shampoo` | boolean |not null, default: false  |
| `safety_amenity_category` | boolean |not null, default: false  |
| `fire_extinguisher` | boolean | not null, default: false |
| `carbon_monoxide_detector` | boolean | not null, default: false |
| `smoke_detector` | boolean |not null, default: false  |
| `first_aid_kit` | boolean | not null, default: false |
| `not_included_amenity_category` | boolean | not null, default: false |
| `washer` | boolean | not null, default: false |
| `private_entrance` | boolean | not null, default: false |
| `sleeping_arrangements` | string | not null |
| `house_rules` | text| not null |
| `cancellation_policy` | text | not null |
| `getting_around` | text | not null |
| `address` | string | not null |
| `directions` | text | not null |
| `house_manual` | text | not null |
| `lock_instructions` | text |  |
| `num_reviews` | integer | not null |

### Associations
* Belongs to a `host` through the foreign key `host_id`
* Has many `spot_photos` through the `spot_photos` foreign key `spot_id`
* Has many `photos` through spot_photos table
* Has many `bookings` through the `bookings` foreign key `spot_id`
* Has many `reviews`

### Indices
* `id`
* `host_id`
---

## spot_photos
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| :-----:|
| `id` | integer | primary key, not null |
| `photo_id` | integer | foreign key, not null |
| `spot_id` | integer | foreign key, not null |


### Associations
* Belongs to a `photo`
* Belongs to a `spot`

### Indices
* `id`
* `photo_id`
* `spot_id`

---
## photos
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| :-----:|
| `id` | integer | primary key, not null |
| `url` | string | not null |

### Associations
* Has one `spot` through joins table `spot_photos`

### Indices
* `id`

---
## bookings
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| :-----:|
| `id` | integer | primary key, not null |
| `reservation_code` | string | not null |
| `traveler_id` | integer | foreign key, not null |
| `spot_id` | integer | foreign key, not null |
| `check_in` | datetime | not null |
| `check_out` | datetime | not null |
| `total_cost` | integer | not null |
| `num_guests` | integer | not null |


### Associations
* Belongs to a `traveler` through the foreign key `traveler_id`
* Belongs to a `spot` through the foreign key `spot_id`
* Has one `host` through the `spot` association

### Indices
* `id`
* `traveler_id`
* `spot_id`

---
## reviews
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| :-----:|
| `id` | integer | primary key, not null |
| `user_id` | integer | foreign key, not null |
| `spot_id` | integer | foreign key, not null |
| `accuracy` | integer | not null |
| `communication` | integer | not null |
| `cleanliness` | integer | not null |
| `location` | integer | not null |
| `check_in_process` | integer | not null |
| `value` | integer | not null |
| `review_description` | text | not null |

### Associations
* Belongs to a `user` through the `user_id` foreign key
* Belongs to a `spot` through the foreign key `spot_id`

### Indices
* `id`
* `user_id`
* `spot_id`

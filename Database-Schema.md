[< Home](https://github.com/cscov/StarWarsBnb/wiki)
***

## users
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| :-----:|
| id      | integer | primary key, not null |
| email_address | string | not null |
| password_digest | string | not null, unique |
| session_token | string | not null |
| first_name | string | not null |
| city | string | not null |
| join_date | date | not null |
| num_reviews | integer | not null |
| num_references | integer | not null |
| verified | boolean | |
| bio | text | not null |
| city | string | not null |
| avatar | string | not null |
| phone_number | string | not null |

### Associations
* Can have many bookings
* Can have many reviews
* Can have many spots
### Indices
* id
***
## spots
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| :-----:|
| id      | integer | primary key, not null |
| host_id | integer | foreign key, not null |
| rental_type | string | not null |
| title | string | not null |
| city | string | not null |
| num_guests | integer | not null |
| num_bedrooms | integer | not null |
| num_baths | integer | not null |
| num_beds | integer | not null |
| price| integer | not null |
| description | text | not null |
| basic_amenity_category | boolean | not null |
| wifi | boolean |not null|
| indoor_fireplace | boolean | not null|
| TV | boolean |not null |
| iron | boolean | not null|
| essentials | boolean | not null|
| heating | boolean |not null |
| air_conditioning | boolean |not null |
| hot_water | boolean | not null|
| facilities_amenity_category | boolean |not null |
| parking | boolean |not null |
| hot_tub | boolean | not null|
| dining_amenity_category | boolean | not null|
| kitchen | boolean | not null|
| guest_access_amenity_category | boolean | not null|
| lockbox | boolean | not null|
| bed_bath_amenity_category | boolean | not null|
| hangers | boolean |not null |
| hair_dryer | boolean | not null|
| shampoo | boolean |not null |
| safety_amenity_category | boolean |not null |
| fire_extinguisher | boolean | not null|
| carbon_monoxide_detector | boolean | not null|
| smoke_detector | boolean |not null |
| first_aid_kit | boolean | not null|
| not_included_amenity_category | boolean | not null|
| washer | boolean | not null|
| private_entrance | boolean | not null|
| sleeping_arrangements | string | not null |
| house_rules | text| not null |
| cancellation_policy | text | not null |
| num_reviews | integer | not null |
| num_stars | float | not null |
| superhost | boolean | not null |
| city_description | text | not null |
| getting_around | text | not null |

### Associations
* Belongs to a host through the foreign key `host_id`
* Has many photos through spot_photos table
* Has many co-hosts through cohosts table
* Has many bookings
* Has many reviews

### Indices
* id
* host_id
---

## spot_photos
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| :-----:|
| id | integer | primary key, not null |
| photo_id | integer | foreign key, not null |
| spot_id | integer | foreign key, not null |

### Associations
* Belongs to a photo
* Belongs to a spot

### Indices
* id
* photo_id
* spot_id

---
## photos
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| :-----:|
| id | integer | primary key, not null |
| url | string | not null |

### Associations
* Has one spot through joins table `spot_photos`

### Indices
* id

---
## cohosts
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| :-----:|
| id | integer | primary key, not null |
| host_id | integer | foreign key, not null |
| spot_id | integer | foreign key, not null |

### Associations
* Belongs to a user through the foreign key `host_id`
* Belongs to a spot through the foreign key `spot_id`

### Indices
* id
* host_id
* spot_id

---
## bookings
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| :-----:|
| photo | string | not null |
| reservation_code | string | not null |
| traveler_id | integer | foreign key, not null |
| spot_id | integer | foreign key, not null |
| check_in | date | not null |
| check_out | date | not null |
| lock_instructions | text |  |
| address | string | not null |
| total_cost | integer | not null |
| directions | text | not null |
| house_manual | text | not null |

### Associations
* Belongs to a user through the foreign key `traveler_id`
* Belongs to a spot through the foreign key `spot_id`

### Indices
* id
* traveler_id
* spot_id

---
## reviews
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| :-----:|
| id | integer | primary key, not null |
| user_id | integer | foreign key, not null |
| spot_id | integer | foreign key, not null |
| accuracy | integer | not null |
| communication | integer | not null |
| cleanliness | integer | not null |
| location | integer | not null |
| check_in_process | integer | not null |
| value | integer | not null |
| review_description | text | not null |

### Associations
* Belongs to a user through the `user_id` foreign key
* Belongs to a spot through the foreign key `spot_id`

### Indices
* id
* user_id
* spot_id

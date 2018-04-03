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

### Associations
* Can have many bookings
* Can have many reviews
* Can have many spots
### Indexes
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
| cohost_id | integer |  |

### Associations
* belongs to a host through the foreign key `host_id`
* belongs to a co-host through the foreign key `cohost_id`

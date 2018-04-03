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

### Associations
* belongs to a host through the foreign key `host_id`
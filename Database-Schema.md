[< Home](https://github.com/cscov/StarWarsBnb/wiki)
***

## users
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| :-----:|
| id      | integer | primary key, not null |
| email_address | string | not null |
| password_digest | string | not null, unique |
| session_token | string | not null |

### Associations
* can have many bookings
* can have many reviews

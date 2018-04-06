[< Home](https://github.com/cscov/StarWarsBnb/wiki)
***

## Functional Component Hierarchy
* Root
  * App
    * NavBar
    * MainPage (all other Components are rendered inside here)
    * Footer

![general structure](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/general.png)

## Nav Bar
* Nav Bar
  * Route: `/`
  * Components:
    * `SessionButtonsContainer + SessionButtons`
      * State: `session`

![nav bar](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/nav_bar.png)

## Session Form
* Route: `/`
* Components:
  * `SessionFormContainer`
    *  `SessionModal`

![session form](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/sessionform.png)

## Spots
* `SpotsIndexContainer  +  SpotsIndex (can be reused!)`
  * Route: `/#/rooms`
  * State: spots
  * Components:
      * `SpotsIndexItemContainer + SpotsIndexItem`
        * State: `spots[:id]`

![spots - high level](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/spots.png)


![spots index item](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/spots_index_item.png)

### Spots Show
* Spots Show page - high level
  * Route: `/#/rooms/:id`
  * Components:
    * `Spot Details Container and Component`
      * `Booking Form Container and Component`
      * `Reviews Index Container and Component`
        * Route: `/#/rooms/:id/reviews`
        * `Reviews Index Item`
          * `User Info`
          * State: `users, reviews`

![spot show page](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/spot_show.png)

![spot details](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/spot_details.png)


![booking form](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/booking_form.png)

![reviews index](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/reviews_index.png)

![review index item](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/review_index_item.png)

![user info in review](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/user_info_in_review.png)

## Bookings
* Booking Show page - high level
  * Route: `/#/trips/:id`, `/#/trips/:id/edit`
  * Components:
    * `Booking - Host Info Container and Component`
      * State: `bookings, users, spots`

![Booking show](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/booking_show.png)

![Booking - host info](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/booking_host_info.png)

## Spots Search
* Spots Search - high level
  * Route: `/#/search`
  * Components:
    * `Search Form Container and Component`
      * `Predictive Search Functionality`
      * `Recent Searches Container and Component`
      * State: `spots`

![spots search - high level](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/spots_search.png)

![search form](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/search_form.png)

![predictive search](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/spots_search_-_predictive.png)

![recent searches](https://github.com/cscov/StarWarsBnb/blob/master/wireframes/v3/recent_searches.png)

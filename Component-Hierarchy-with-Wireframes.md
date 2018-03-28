[< Home](https://github.com/cscov/StarWarsBnb/wiki)
***

## General
* App
  * NavBar
  * MainPage (all other Components are rendered inside here)
  * Footer

## Session Form
* SessionFormModalContainer
  *  SessionFormModal

## Spots
* SpotsCategoriesContainer (can be reused!)
  * SpotsCategories
* Upsell
* SpotsIndexContainer (can be reused!)
  * SpotsIndex
* SpotsListItemContainer
  * SpotsListItem

## Bookings
* BookingDetailsContainer
  * BookingDetails
* BookingFormContainer
  * BookingForm
* ReviewsIndexContainer
  * ReviewsIndex
    * ReviewsListItem
* SpotsIndexContainer(reused from Spots Component)
  * SpotsIndex
    * SpotListItem

## Spots Search
* Search Bar
### Spots Search - Empty
* SpotsCategoriesContainer
  * SpotsCategories
* RecentSearchesContainer
  * RecentSearches
### Spots Search - Predictive Search
* SpotsSearchCitiesContainer
  * SpotsSearchCities
### Search Results (same as Spots)
* SpotsIndexContainer
  * SpotsIndex
    * SpotsListItem

## Reviews (sub-component of Bookings)
* ReviewsContainer
  * ReviewsIndex
    * ReviewListItem
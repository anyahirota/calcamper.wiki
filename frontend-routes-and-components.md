# Frontend Routes
Our components are organized as follows:
* `Root`
  * `App`
    * `Navbar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `Navbar` and `Footer`.
* `/`
  * `Splash`
  * `SpotsCategoryComponent`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/spots`
  * `SpotsIndex`
  * `MapsComponent`
* `/spots/:id`
  * `SpotComponent`
  * `BookingForm`
  * `ReviewsForm`
  * `ReviewsIndex`
    * `ReviewsIndexItem`
      * `HelpfulsComponent`
  * `MapsComponent`
* `/bookings/new`
  * `BookingForm`
* `/bookings/:bookingId/edit`
  * `BookingForm`
* `users/:user_id/bookings`
  * `UserBookingsIndex`
    * `UserBookingsIndexItem`

Note for Michelle: I am thinking that the search/ category features will be included in the `SpotsIndex`, but I am not sure how this will work. 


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
  * `SpotsCategory`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/spots`
  * `SpotsIndex`
  * `Maps`
* `/spots/:id`
  * `Spot`
  * `BookingForm`
  * `ReviewsForm`
  * `ReviewsIndex`
    * `ReviewsIndexItem`
      * `Helpfuls`
  * `Maps`
* `/bookings/new`
  * `BookingForm`
* `/bookings/:bookingId/edit`
  * `BookingForm`
* `users/:userId/bookings`
  * `UserBookingsIndex`
    * `UserBookingsIndexItem`

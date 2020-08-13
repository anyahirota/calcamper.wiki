# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` -returns a user to access a list of all bookings
* `POST /api/users` -sign up
### `session`
* `POST /api/session` -log in
* `DELETE /api/session` -log out
### `spots`
* `GET /api/spots` -returns index of all the spots or categories of spots
* `GET /api/spots/:id` -return a spot
### `bookings` 
* `POST /api/users/:user_id/bookings` -create a booking
* `PATCH /api/users/:user_id/bookings/:id` -update a booking
* `DELETE /api/users/:user_id/bookings` -delete a booking
### `reviews`
* `POST /api/spots/:spot_id/reviews` -create a review
* `PATCH /api/spots/:spot_id/reviews/:id` -update a review
* `DELETE /api/spots/:spot_id/reviews` -delete a review
### `helpfuls`
* `POST /api/spots/:spot_id/reviews/:review_id/helpfuls` -add a helpful to a review
* `DELETE /api/spots/:spot_id/reviews/:review_id/helpfuls` -delete the added helpful 

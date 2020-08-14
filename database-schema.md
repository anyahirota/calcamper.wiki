
## `users`

| column name     | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`        | string    | not null |
| `last_name`        | string    | not null |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `update_at`       | datetime  | not null                  |

## `spots`

| column name              | data type | details                   |
|----------------------------|-----------|---------------------------|
| `id`                       | integer   | not null, primary key     |
| `name`                     | string    | not null, indexed, unique |
| `host_id`                  | integer   | not null, indexed, foreign key         |
| `description`              | text      | not null                  |
| `lat`                 | float    | not null                  |
| `lng`                 | float    | not null                  |
| `park`                 | string    | not null                  |
| `type`                     | string    | not null                  |
| `price_per_night`                    | float    | not null                  |
| `minimum_nights`            | integer   | not null                  |
| `maximum_occupancy`            | integer   | not null                  |
| `nearby_attractions`       | string    | not null                  |
| `lodging_provided`         | string    |                           |
| `campsite_area`            | string    |                           |
| `camping_vehicles_details` | string    |                           |
| `essentials`               | string    | not null                  |
| `amenities`                | string    | not null                  |
| `activities`               | string    |                           |
| `terrain`                  | string    |                           |
| `weather`                  | string    |                           |
| `elevation`                | string    |                           |
| `distance`                 | string    |                           |
| `check_in_details`         | string    | not null                          |
| `check_out_details`        | string    |  not null                         |
| `cancellation_policy`      | string    |  not null                         |
| `on_arrival`               | string    |  not null                         |
| `booking_acceptance`       | string    |  not null                         |
| `created_at`               | datetime  | not null                  |
| `update_at`                | datetime  | not null                  |
  * `host_id` references `users`

## `bookings`

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `spot_id`        | integer   | not null, indexed, foreign key     |
| `booker_id`      | integer   | not null, indexed, foreign key     |
| `check_in_date`  | date      | not null              |
| `check_out_date` | date      | not null              |
| `total_nights`   | integer   | not null              |
| `total_price`    | float   | not null              |
| `guests`         | integer   | not null              |
| `created_at`     | datetime  | not null              |
| `update_at`      | datetime  | not null              |
  * `spot_id` references `spots`
  * `booker_id` references `users`

## `reviews`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `title`      | string    | not null              |
| `author_id`  | integer   | not null, indexed, foreign key     |
| `body`       | text      | not null              |
| `spot_id`    | integer   | not null, indexed, foreign key     |
| `created_at` | datetime  | not null              |
| `update_at`  | datetime  | not null              |
  * `author_id` references `users`
  * `spot_id` references `spots`

## `helpfuls`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `pressed`    | boolean   | not null              |
| `user_id`    | integer   | not null, indexed, foreign key     |
| `review_id`  | integer   | not null, indexed, foreign key     |
| `created_at` | datetime  | not null              |
| `update_at`  | datetime  | not null              |
  * `author_id` references `users`
  * `review_id` references `reviews`

Note: `pressed` refers to whether a user has "pressed" the `helpfuls` button, deeming the review "helpful. 

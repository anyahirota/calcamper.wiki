
## `users`

| column name     | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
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
| `host_id`                  | integer   | not null, indexed         |
| `description`              | text      | not null                  |
| `location`                 | string    | not null                  |
| `type`                     | string    | not null                  |
| `price`                    | string    | not null                  |
| `minimum_night`            | integer   | not null                  |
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
| `check_in_details`         | string    |                           |
| `check_out_details`        | string    |                           |
| `cancellation_policy`      | string    |                           |
| `on_arrival`               | string    |                           |
| `booking_acceptance`       | string    |                           |
| `created_at`               | datetime  | not null                  |
| `update_at`                | datetime  | not null                  |

## `bookings`

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `spot_id`        | integer   | not null, indexed     |
| `booker_id`      | integer   | not null, indexed     |
| `check_in_date`  | date      | not null              |
| `check_out_date` | date      | not null              |
| `total_nights`   | integer   | not null              |
| `total_price`    | integer   | not null              |
| `guests`         | integer   | not null              |
| `created_at`     | datetime  | not null              |
| `update_at`      | datetime  | not null              |

## `reviews`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `title`      | string    | not null              |
| `author_id`  | integer   | not null, indexed     |
| `body`       | text      | not null              |
| `spot_id`    | integer   | not null, indexed     |
| `helpfuls`   | integer   | not null              |
| `created_at` | datetime  | not null              |
| `update_at`  | datetime  | not null              |

## `helpfuls`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `pressed`    | boolean   | not null              |
| `user_id`    | integer   | not null, indexed     |
| `review_id`  | integer   | not null, indexed     |
| `created_at` | datetime  | not null              |
| `update_at`  | datetime  | not null              |

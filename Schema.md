# Dripcamp Schema

### ```users```

| column name        | data type | details                   |
|--------------------|-----------|---------------------------|
| `id`               | integer   | not null, primary key     |
| `first_name`       | string    | not null                  |
| `last_name`        | string    | not null                  |
| `email`            | string    | not null, indexed, unique |
| `zipcode`          | integer   |                           | 
| `session_token`    | string    | not null, indexed, unique |
| `password_digest`  | string    | not null                  |
| `created_at`       | datetime  | not null                  |
| `updated_at`       | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many` reviews
* `has_many` bookings
* `has_one` hosted_campground

### ```campgrounds```

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `host_id`        | integer   | not null, indexed, foreign key |
| `name`           | string    | not null                       |
| `location`       | string    | not null                       |
| `price`          | float     | not null                       |
| `latitude`       | float     | not null                       |
| `longitude`      | float     | not null                       |
| `min_nights`     | integer   | not null                       |
| `max_guests`     | integer   | not null                       |
| `num_sites`      | integer   | not null                       |
| `cabin`          | boolean   | not null                       |
| `parking`        | boolean   | not null                       |
| `campfires`      | boolean   | not null, default: false       |
| `toilets`        | boolean   | not null, default: false       |
| `pets`           | boolean   | not null, default: false       |
| `wifi`           | boolean   | not null, default: false       |
| `bins`           | boolean   | not null, default: false       |
| `potable_water`  | boolean   | not null, default: false       |
| `showers`        | boolean   | not null, default: false       |
| `picnic_table`   | boolean   | not null, default: false       |
| `kitchen`        | boolean   | not null, default: false       |
| `activities`     | array     | not null                       |
| `checkin_time`   | string    | not null                       |
| `checkout_time`  | string    | not null                       |
| `description`    | text      | not null                       |

* `host_id` references `users`
* `review_ids` references `reviews`
* index on `host_id`
* `has_many` reviews
* `has_many` bookings
* `belongs_to` user (host)
* `cabin` true => "cabin, false => "tents"
* `get_to` true => "park", false => "walk_to"
* `location` is area campground belongs to ("Seattle", "San Francisco", etc)
* `activities` is an array that can only include certain values ("biking", "hiking", "fishing", etc)
* `checkin_time` and `checkout_time` is time of day to check in/out ("after 12pm", "before 2pm")

### ```bookings```

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `campground_id` | integer   | not null, indexed, foreign key |
| `user_id`       | integer   | not null, indexed, foreign key |
| `booked_price`  | integer   | no# Dripcamp Schema

### ```users```

| column name        | data type | details                   |
|--------------------|-----------|---------------------------|
| `id`               | integer   | not null, primary key     |
| `first_name`       | string    | not null                  |
| `last_name`        | string    | not null                  |
| `email`            | string    | not null, indexed, unique |
| `zipcode`          | integer   |                           | 
| `session_token`    | string    | not null, indexed, unique |
| `password_digest`  | string    | not null                  |
| `created_at`       | datetime  | not null                  |
| `updated_at`       | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many` reviews
* `has_many` bookings
* `has_one` hosted_campground

### ```campgrounds```

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `host_id`        | integer   | not null, indexed, foreign key |
| `name`           | string    | not null                       |
| `location`       | string    | not null                       |
| `price`          | float     | not null                       |
| `latitude`       | float     | not null                       |
| `longitude`      | float     | not null                       |
| `min_nights`     | integer   | not null                       |
| `max_guests`     | integer   | not null                       |
| `num_sites`      | integer   | not null                       |
| `cabin`          | boolean   | not null                       |
| `parking`        | boolean   | not null                       |
| `campfires`      | boolean   | not null, default: false       |
| `toilets`        | boolean   | not null, default: false       |
| `pets`           | boolean   | not null, default: false       |
| `wifi`           | boolean   | not null, default: false       |
| `bins`           | boolean   | not null, default: false       |
| `potable_water`  | boolean   | not null, default: false       |
| `showers`        | boolean   | not null, default: false       |
| `picnic_table`   | boolean   | not null, default: false       |
| `kitchen`        | boolean   | not null, default: false       |
| `activities`     | array     | not null                       |
| `checkin_time`   | string    | not null                       |
| `checkout_time`  | string    | not null                       |
| `description`    | text      | not null                       |

* `host_id` references `users`
* `review_ids` references `reviews`
* index on `host_id`
* `has_many` reviews
* `has_many` bookings
* `belongs_to` user (host)
* `cabin` true => "cabin, false => "tents"
* `get_to` true => "park", false => "walk_to"
* `location` is area campground belongs to ("Seattle", "San Francisco", etc)
* `activities` is an array that can only include certain values ("biking", "hiking", "fishing", etc)
* `checkin_time` and `checkout_time` is time of day to check in/out ("after 12pm", "before 2pm")

### ```bookings```

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `campground_id` | integer   | not null, indexed, foreign key |
| `user_id`       | integer   | not null, indexed, foreign key |
| `num_guests`    | integer   | not null                       |
| `booked_price`  | float     | not null                       |
| `checkin_date`  | datetime  | not null                       |
| `checkout_date` | datetime  | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* `campground_id` references `campgrounds`
* `user_id` references `users`
* index on `user_id`
* index on `campground_id`
* `belongs_to` campground
* `belongs_to` user (bookee)

### ```reviews```

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `author_id`     | integer   | not null, indexed, foreign_key |
| `campground_id` | integer   | not null, indexed, foreign_key |
| `recommended`   | boolean   | not null, default: false       |
| `body`          | text      | not null                       |
| `created_at`    | datetime  | not null                       |

* `author_id` references `users`
* `campground_id` references `campgrounds`
* index on `author_id`
* index on `campground_id`
* `belongs_to` user (author)
* `belongs_to` campground
t null                       |
| `num_guests`    | integer   | not null                       |
| `checkin_date`  | datetime  | not null                       |
| `checkout_date` | datetime  | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* `campground_id` references `campgrounds`
* `user_id` references `users`
* index on `user_id`
* index on `campground_id`
* `belongs_to` campground
* `belongs_to` user (bookee)

### ```reviews```

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `author_id`     | integer   | not null, indexed, foreign_key |
| `campground_id` | integer   | not null, indexed, foreign_key |
| `recommended`   | boolean   | not null, default: false       |
| `body`          | text      | not null                       |
| `created_at`    | datetime  | not null                       |

* `author_id` references `users`
* `campground_id` references `campgrounds`
* index on `author_id`
* index on `campground_id`
* `belongs_to` user (author)
* `belongs_to` campground

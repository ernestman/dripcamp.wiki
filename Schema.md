# Dripcamp Schema

### ```users```

| column name            | data type | details                   |
|------------------------|-----------|---------------------------|
| ```id```               | integer   | not null, primary key     |
| ```first_name```       | string    | not null                  |
| ```last_name```        | string    | not null                  |
| ```email```            | string    | not null, indexed, unique |
| ```zipcode```          | integer   |                           | 
| ```review_ids```       | array     | not null, foreign_key     |
| ```session_token```    | string    | not null, indexed, unique |
| ```password_digest```  | string    | not null                  |
| ```created_at```       | datetime  | not null                  |
| ```updated_at```       | datetime  | not null                  |

* ```review_ids``` references ```reviews```
* ```hosted_locations``` references ```locations```
* index on ```email, unique: true```
* index on ```session_token, unique: true```
* `has_many` reviews
* `has_many` bookings
* `has_one` hosted_locations

### ```locations```

| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| ```id```             | integer   | not null, primary key          |
| ```host_id```        | integer   | not null, indexed, foreign key |
| ```park_name```      | string    | not null                       |
| ```location_name```  | string    | not null                       |
| ```price```          | float     | not null                       |
| ```longitude```      | float     | not null                       |
| ```latitude```       | float     | not null                       |
| ```max_occupants```  | integer   | not null                       |
| ```min_nights```     | integer   | not null                       |
| ```review_ids```     | array     | not null, foreign key          |
| ```bring_tent```     | boolean   | not null, default: false       |
| ```bring_vehicles``` | boolean   | not null, default: false       |
| ```cabin_provided``` | boolean   | not null, default: false       |
| ```toilet```         | boolean   | not null, default: false       |
| ```pets```           | boolean   | not null, default: false       |
| ```campfires```      | boolean   | not null, default: false       |
| ```amenities```      | array     | not null                       |
| ```activities```     | array     | not null                       |
| ```terrain```        | array     | not null                       |
| ```description```    | text      | not null                       |

* ```host_id``` references ```users```
* ```review_ids``` references ```reviews```
* index on ```host_id```
* `has_many` reviews
* `has_many` bookings
* `belongs_to` user (host)

### ```bookings```

| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| ```id```            | integer   | not null, primary key          |
| ```location_id```   | integer   | not null, indexed, foreign key |
| ```host_id```       | integer   | not null, indexed, foreign key |
| ```booked_price```  | integer   | not null                       |
| ```num_guests```    | integer   | not null                       |
| ```checkin_date```  | datetime  | not null                       |
| ```checkout_date``` | datetime  | not null                       |

* ```user_id``` references ```users```
* ```location_id``` references ```locations```
* ```host_id``` references ```users```
* index on ```user_id```
* index on ```location_id```
* index on ```host_id```
* `belongs_to` user (host)
* `belongs_to` location

### ```reviews```

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| ```id```          | integer   | not null, primary key          |
| ```author_id```   | integer   | not null, indexed, foreign_key |
| ```location_id``` | integer   | not null, indexed, foreign_key |
| ```recommended``` | boolean   | not null, default: false       |
| ```body```        | text      | not null                       |
| ```created_at```  | datetime  | not null                       |

* ```author_id``` references ```users```
* ```location_id``` references ```locations```
* index on ```author_id```
* index on ```location_id```
* `belongs_to` user (author)
* `belongs_to` location

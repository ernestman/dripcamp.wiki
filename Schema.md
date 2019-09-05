# Dripcamp Schema

### ```locations```

| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| ```id```             | integer   | not null, primary key          |
| ```host_id```        | integer   | not null, indexed, foreign key |
| ```park_name```      | string    | not null                       |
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

* ```hostId``` references ```users```
* ```reviewIds``` references ```reviews```
* index on ```hostId```

### ```bookings```

| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| ```id```            | integer   | not null, primary key          |
| ```user_id```       | integer   | not null, indexed, foreign key |
| ```location_id```   | string    | not null, indexed, foreign key |
| ```host_id```       | integer   | not null, indexed, foreign key |
| ```booked_price```  | integer   | not null                       |
| ```num_guests```    | integer   | not null                       |
| ```checkin_date```  | datetime  | not null                       |
| ```checkout_date``` | datetime  | not null                       |

* ```userId``` references ```users```
* ```locationId``` references ```locations```
* ```hostId``` references ```users```
* index on ```userId```
* index on ```locationId```
* index on ```hostId```

### ```reviews```

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| ```id```          | integer   | not null, primary key          |
| ```author_id```   | integer   | not null, indexed, foreign_key |
| ```location_id``` | integer   | not null, indexed, foreign_key |
| ```recommended``` | boolean   | not null, default: false       |
| ```body```        | text      | not null                       |
| ```created_at```  | datetime  | not null                       |

* ```authorId``` references ```users```
* ```locationId``` references ```locations```
* index on ```authorId```
* index on ```locationId```

### ```users```

| column name            | data type | details                   |
|------------------------|-----------|---------------------------|
| ```id```               | integer   | not null, primary key     |
| ```first_name```       | string    | not null                  |
| ```last_name```        | string    | not null                  |
| ```email```            | string    | not null, indexed, unique |
| ```review_ids```       | array     | not null, foreign_key     |
| ```hosted_locations``` | array     | not null, foreign key     |
| ```session_token```    | string    | not null, indexed, unique |
| ```password_digest```  | string    | not null                  |
| ```created_at```       | datetime  | not null                  |
| ```updated_at```       | datetime  | not null                  |

* ```reviewIds``` references ```reviews```
* ```hostedLocations``` references ```locations```
* index on ```email, unique: true```
* index on ```session_token, unique: true```
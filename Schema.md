# Dripcamp Schema

### Locations

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| hostId        | integer   | not null, indexed, foreign key |
| parkName      | string    | not null                       |
| price         | float     | not null                       |
| maxOccupants  | integer   | not null                       |
| minNights     | integer   | not null                       |
| reviewIds     | array     | not null, foreign key          |
| bringTent     | boolean   | not null, default: false       |
| bringVehicles | boolean   | not null, default: false       |
| cabinProvided | boolean   | not null, default: false       |
| toilet        | boolean   | not null, default: false       |
| pets          | boolean   | not null, default: false       |
| campfires     | boolean   | not null, default: false       |
| amenities     | array     | not null                       |
| activities    | array     | not null                       |
| terrain       | array     | not null                       |
| description   | text      | not null                       |
| imageUrls     | array     | not null                       |

* ```hostId``` references ```users```
* ```reviewIds``` references ```reviews```
* index on ```hostId```

### Bookings

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| userId       | integer   | not null, indexed, foreign key |
| locationId   | string    | not null, indexed, foreign key |
| hostId       | integer   | not null, indexed, foreign key |
| bookedPrice  | integer   | not null                       |
| numGuests    | integer   | not null                       |
| checkinDate  | datetime  | not null                       |
| ckeckoutDate | datetime  | not null                       |

* ```userId``` references ```users```
* ```locationId``` references ```locations```
* ```hostId``` references ```users```
* index on ```userId```
* index on ```locationId```
* index on ```hostId```

### Reviews

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| authorId    | integer   | not null, indexed, foreign_key |
| locationId  | integer   | not null, indexed, foreign_key |
| recommended | boolean   | not null, default: false       |
| body        | text      | not null                       |
| createdAt   | datetime  | not null                       |

* ```authorId``` references ```users```
* ```locationId``` references ```locations```
* index on ```authorId```
* index on ```locationId```

### Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| firstName       | string    | not null                  |
| lastName        | string    | not null                  |
| email           | string    | not null, indexed, unique |
| reviewIds       | array     | not null, foreign_key     |
| hostedLocations | array     | not null, foreign key     |
| iconImgUrl      | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* ```reviewIds``` references ```reviews```
* ```hostedLocations``` references ```locations```
* index on ```email, unique: true```
* index on ```session_token, unique: true```
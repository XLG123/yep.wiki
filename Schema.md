## PSQL Database
### `users`
column name | data type | details 
------------|:---------:|:-------
`id`        |  bigint   | not null, primary key
`username`  |  string   | not null, indexed, unique
`email`     |  string   | not null, indexed, unique
`zip_code`  |  string   | not null
`birthday`  |  string   |
`password_digest`| string | not null
`session_token`  | string | not null, indexed, unique
`created_at`| datetime  | not null
`updated_at`| datetime  | not null
- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `user` has many `reviews`  

### `reviews`
column name | data type | details
------------|:---------:|--------
`id`        |   bigint  | not null, primary key
`rating`    |  integer  | not null
`body`      |   text    | not null
`user_id`   |   bigint  | not null, foreign key
`business_id`|  bigint  | not null, foreign key
`created_at` | datetime | not null
`updated_at` | datetime | not null
- `user_id` references `user`
- `business_id` references `business`
- `review` belongs to `user`
- `review` belongs to `business`
- `rating` validates on `inclusion: { in: 1..5 }`
- index on `{user_id, business_id}, unique: true`  

### `businesses`
column name | data type | details
------------|:---------:|--------
`id`        |   bigint  | not null, primary key
`name`      |   string  | not null
`city`      |   string  | not null
`state`     |   string  | not null
`zip_code`  |   string  | not null
`latitude`  |   float   | not null
`longitude` |   float   | not null
`price_range`|  string  | not null
`phone_number`| string  | not null
`category`  |   string  | not null 
`created_at`|  datetime | not null
`updated_at`|  datetime | not null  
- `business` has many `reviews`
- `business` has many reviewers through: `reviews` source: `user`
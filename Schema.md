## PSQL Database
### `users`
column name | data type | details 
------------|:---------:|:-------
`id`        |  bigint   | not null, primary key
`username`  |  string   | not null, indexed, unique
`email`     |  string   | not null, indexed, unique
`password_digest`| string | not null
`session_token`  | string | not null, indexed, unique
`created_at`| datetime  | not null
`updated_at`| datetime  | not null
- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- A `user` has many `reviews`  

### `reviews`
column name | data type | details
------------|:---------:|--------
`id`        |   bigint  | not null, primary key
`rating`    |  integer  | not null
`body`      |   text    | not null
`user_id`   |   bigint  | not null
`business_id`|  bigint  | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null
- `user_id` references `user`
- `business_id` references `business`
- A `review` belongs to a `user`
- A `review` belongs to a `business`
- `rating` validates on `inclusion: { in: 1..5 }`
- index on `{user_id, business_id}, unique: true`
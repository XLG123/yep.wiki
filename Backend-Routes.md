# HTML

- `GET` / - `StaticPagesController#FrontendIndex`  

## API Endpoints
### `users`  
- `GET /api/users` - return a list of users
- `POST /api/users` - create a new user
- `PATCH /api/users/:id` - updates a specific user with edited information
- `GET /api/users/:id` - return a specific user given an user id
- `DELETE /api/users/:id` - delete a specific user given an user id

### `session`
- `GET /api/session` - restore session
- `POST /api/session` - create a new session to login the user when they provide the correct email and password
- `DELETE /api/session` - logout the user

### `businesses`
- `GET /api/businesses` - return a list of businesses
- `POST /api/businesses` - create a new business
- `GET /api/businesses/:id` - return a specific business given a business id

### `reviews`
- `GET /api/reviews` - return a list of reviews
- `POST /api/reviews` - create a new review with the required params of rating and body
- `GET /api/reviews/:id` - return a specific review given a review id
- `PATCH /api/reviews/:id` - update a specific review given a review id
- `DELETE /api/reviews/:id` - delete a specific review given a review id

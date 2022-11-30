# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `SHOW /api/users/:id` - returns user profile and home
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `businesses`
+ `GET /api/businesses` - returns relevant businesses (filtered by `data`/`params`)
+ `GET /api/business/:id` - returns business
+ `POST /api/business` - create a business
+ `PATCH /api/businesses/:id` - edit a business
+ `DELETE /api/businesses/:id` - remove a business

### `reviews`
+ `POST /api/reviews` - create a review of a business
+ `PATCH /api/reviews` - edit a review
+ `DELETE /api/likes/:id` - delete a review
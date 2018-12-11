# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`


# API Endpoints

## `users`
* `POST /api/users` - Create new user
* `GET /api/users/:user_id` - returns information on a single user for a profile page

## `session`
* `POST /api/session` - Login
* `DELETE /api/session` - Logout

## `businesses`
* `GET /api/buisnesses` - Returns a list of all buisness (filtered by search criteria)
* `POST /api/businesses` - Create a new buisness
* `GET /api/businesses/:business_id` - Returns information on a buisness including reviewa (through asoctiation)
* `PATCH /api/businesses/:business_id` - Update a buisnesses information

## `reviews`
* `POST /api/businesses/:business_id/reviews` - Create a new review nested on a buisness show page
* `PATCH /api/reviews/:review_id` - Update and existing view
* `DELETE /api/reviews/:review_id` - Remove a review
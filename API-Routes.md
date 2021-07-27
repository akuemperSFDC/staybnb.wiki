## Authentication/Authorization

> * GET /api/auth - authenticates the user
> * GET /api/auth/logout - logs the user out
> * GET /api/auth/unauthorized - return unauthorized JSON
> * POST /api/auth/login - logs the user in
> * POST /api/auth/signup - registers the new user in the database

## Users

> * GET /api/users - returns a list of all the users
> * GET /api/users/<int:user_id> returns details on an individual user
> * PUT /api/users/<int:user_id> - edit user information if logged in

## Listings

> * GET /api/listings - returns a list of all the listings
> * GET /api/listings/<int:users_id> - returns all of the listings associated with one user (a user can have/host multiple listings)
> * GET /api/listings/<int:listing_id> - returns one listing based on listing id
> * GET /api/listings/<city_state> - returns listings based on city and state
> * POST /api/listings - create a new listing
> * PUT /api/listings - edit a listing
> * DELETE /api/listings/<int:listing_id> - delete a listing 

## Reviews

> * GET /api/reviews - returns a list of all reviews
> * GET /api/reviews/<int:user_id> - returns a list of all reviews by a specified user
> * GET /api/reviews/<int:listing_id> - returns a list of all reviews for a specified listing
> * POST /api/reviews - create a review
> * PUT /api/reviews - edit a review
> * DELETE /api/reviews - delete a review

## Bookings
> * GET /api/bookings - return all bookings
> * GET /api/bookings/<int:user_id> - return all bookings for a specified user
> * GET /api/bookings/<int:listing_id> - return all bookings for a specified property/listing
> * POST /api/bookings - create a new booking
> * PUT /api/bookings - edit a booking
> * DELETE /api/bookings - delete a booking







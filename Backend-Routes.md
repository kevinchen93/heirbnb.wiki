# Backend Routes

## HTML 
* `GET /` `StaticPagesController#Root`

## API Endpoints
### `users`
* `GET /api/users` - Get the user information of bio, listings, and reviews 
* `POST /api/users` - Sign up

### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `listings`
* `GET /api/listings` - Get all listings
* `GET /api/listings/:listingId` - Get specified listing
* `POST /api/listings` - Create listing
* `PATCH /api/listings/:listingId` - Update listing
* `DELETE /api/listings/:listingId` - Remove listing

### `bookings`
* `GET /api/users/:userId/bookings` - Get all bookings of specified user
* `GET /api/listings/:listingId/bookings` - Get all bookings of specified listing
* `PATCH /api/users/:userId/bookings` - Update bookings of specified user
* `DELETE /api/users/:userId/bookings` - Cancel specified booking of specified user

### `reviews`
* `GET /api/listings/:listingId/reviews` - Get all reviews of specified listing
* `POST /api/listings/:listingId/reviews` - Create a review

### Notes
* `GET /api/inbox` - Get all messages??
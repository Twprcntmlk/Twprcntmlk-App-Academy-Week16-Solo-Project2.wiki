## Session
* POST /api/session - Sign in
* DELETE /api/session - Log out

## Users
* GET /api/users - Returns the all user data.
* POST /api/users - Create a new user.
* GET /api/users/:id - Returns a single user's information.
  * Returns the UserProfile page
* PATCH /api/users/:id - Edits an user's info 

## Listings 
* GET /api/listings - Returns all Listings for a user.
* GET /api/listings/:id - Returns information for a single Listing.
* POST /api/listings - Creates a new Listing.
* PATCH /api/listings/:id - Edits an existing Listing.
* DELETE /api/listings/:id - Destroys an existing Listing.

## Reservations
* GET /api/reservations - Returns all reservations for a user.
  * Returns the Listings page
* GET /api/reservations/:id - Returns information for a single reservation.
* POST /api/reservations  - Creates a new reservation.
* PATCH /api/reservations /:id - Edits an existing reservation.
* DELETE /api/reservations /:id - Destroys an existing reservation.

## Reviews 
* GET /api/reviews- Returns reviews for a user.
* POST /api/reviews  - Creates a new review.
* PATCH /api/reviews:id - Edits an existing creview.
* DELETE /api/reviews:id - Destroys an existing review.
------------------------------------------------------------------------
## Bonus - Messages
* GET /api/messages - Returns messages for a user/host
* POST /api/messages- Adds messages for a user/host

## Bonus - Hosts
* GET /api/hosts - Returns the all host data.
* POST /api/hosts - Create a new hosts.
* GET /api/hosts/:id - Returns a single hosts's information.
* PATCH /api/hosts/:id - Edits an hosts's info 

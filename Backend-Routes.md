
# HTML
    * ```GET /``` ```StaticPagesController#root```
# API Endpoints

## ```users```
    * ```POST /api/users``` - allows users to sign up
    * ```SHOW /api/users/:id``` - shows current user's show page
        * user show page will have show, create, update, and delete for bookings

## ```session```
    * ```POST /api/session``` - login user
    * ```DELETE /api/session``` - logout user

## ```locations```
    * ```GET /api/locations``` - location index 
    * ```GET /api/location/:id``` - location show
        * location show will render review form
        * location show will render the reviews index

## ```bookings```
    * ```GET /api/bookings``` - bookings index
    * ```POST /api/bookings``` - book a location
    * ``` PATCH /api/bookings/:id``` - bookings edit
    * ```DELETE /api/bookings/:id``` - cancel booking
## ```reviews```
    * ```POST /api/reviews``` - create review

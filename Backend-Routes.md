
# HTML
    * ```GET /``` ```StaticPagesController#root```
# API Endpoints

## ```users```
    * ```POST /api/users``` - allows users to sign up

## ```session```
    * ```POST /api/session``` - login user
    * ```DELETE /api/session``` - logout user

## ```locations```
    * ```GET /api/locations``` - location index 
    * ```GET /api/location/:id``` - location show

## ```bookings```
    * ```GET /api/bookings/:id``` - bookings show
    * ```POST /api/bookings``` - book a location
    * ``` PATCH /api/bookings/:id``` - bookings edit
    * ```DELETE /api/bookds/:id``` - cancel booking
## ```reviews```
    * ```POST /api/reviews``` - create review

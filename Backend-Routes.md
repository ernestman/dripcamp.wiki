
# HTML
* ```GET /``` ```StaticPagesController#root```
# API Endpoints

## ```users```
* ```POST /api/users``` - allows users to sign up
* ```GET /api/users/:id``` - shows current user's show page
    * user show page will have show, create, update, and delete for bookings

## ```session```
* ```POST /api/session``` - login user
* ```DELETE /api/session``` - logout user

## ```campgrounds```
* ```GET /api/campgrounds``` - campground index 
* ```GET /api/campground/:id``` - campground show
    * campground show will render review form
    * campground show will render the reviews index

## ```bookings```
* ```GET /api/bookings``` - bookings index
* ```POST /api/bookings``` - book a campground
* ``` PATCH /api/bookings/:id``` - bookings edit
* ```DELETE /api/bookings/:id``` - cancel booking
## ```reviews```
* ```POST /api/reviews``` - create review

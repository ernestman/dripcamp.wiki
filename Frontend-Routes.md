# Frontend Routes

### Components:
* ```Root```
    * ```App```
        * ```NavBar```
        * (main components)
        * ```Footer```

These routes will be defined in App and will render certain components between ```NavBar``` and ```Footer```

* ```/```
    * ```Splash```

* ```/login```
    * ```LoginForm```

* ```/signup```
    * ```SignupForm```

* ```/users/:userId```
    * ```ProfileComponent```
    * ```BookingIndex```
        * ```BookIndexItem```
    * ```BookingForm```
        * update/destroy
    * only available when loggin in

* ```/campgrounds```
    * ```CampgroundIndex```

* ```/campgrounds/:id```
    * ```CampgroundShow```
        * ```BookingCreateForm```
        * ```ReviewCreateForm```
        * ```ReviewIndex```
        * campgrounds component will render the review form
        * campgrounds component will show index of reviews


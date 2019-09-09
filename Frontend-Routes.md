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
        * create/update/destroy

* ```/locations```
    * ```LocationIndex```

* ```/locations/:id```
    * ```LocationShow```
        * locations component will render the review form
        * locations component will show index of reviews
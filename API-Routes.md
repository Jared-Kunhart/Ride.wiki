# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Splash
This route renders the landing page of the app. Unless a user is logged in, this is the only page accessible. Users can sign up, log in, or log in as a demo user from this page.
    
* GET /

# Users

    * GET /signup
    * POST /signup
    * GET /login
    * POST /login

# Trips
    
    * POST /trip/:tripId
    * GET /trip/:tripId
    * PUT /trip/:tripId
    * DELETE /trip/:tripId

# Reviews

    * GET /reviews/:userId   
        _Lyft & Uber have a unique review system. You can only see a drivers rating, you can't see that drivers specific reviews,
         You can however see any reviews you have left for drivers. So it would get any reviews you have left for drivers._

    * POST /reviews/:userId
        _Posts a review to a driver that has is_driver=True and that drivers user_id_    

    * PUT /reviews/:userId/:reviewId
        _Updates a review on a specific driver_

    * DELETE /reviews/:userId/:reviewId
        _Delete's a review on a specific driver_
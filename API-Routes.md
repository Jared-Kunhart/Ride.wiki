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

****No get unless a trip is actually created****

* GET /trip/:tripId
* PUT /trip/:tripId
* DELETE /trip/:tripId

# Reviews

* GET /reviews/:userId/reviews

****Lyft & Uber have a unique review system. You can only see a drivers rating, you can't see that drivers specific reviews,
You can however see any reviews you have left for drivers. So it would get any reviews you have left for drivers.****

* POST /reviews/:userId/reviews/:reviewId

****Posts a review. Eventually it should post a review to your review collection, as well as a user_id for the driver and the drivers reviews,
IE: user.id 2 is_driver picks up user.id 3 is_driver=false. user.id 3 posts a rating/review of user.id 2 which saves the drivers rating That review gets saved to reviews/3/reviews. I should have probably left users and drivers a separate table. But for simplicity, review should only attach to the passenger user_id****

* PUT /reviews/:userId/reviews/:reviewId

****Updates a review on a specific driver****

* DELETE /reviews/:userId/reviews/:reviewId

****Delete's a review on a specific driver****
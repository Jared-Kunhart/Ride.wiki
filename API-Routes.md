# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Splash
This route renders the landing page of the app. Unless a user is logged in, this is the only page accessible. Users can sign up, log in, or log in as a demo user from this page.

    - GET /

## Users
* Users can sign up, log in, or log in as demo user.
    
    - GET /signup
    - POST /signup
    - GET /login
    - POST /login

## Trips
    
    - POST /trip/:tripId
    - GET /trip/:tripId
    - PUT /trip/:tripId
    - DELETE /trip/:tripId

## Reviews
    - GET /reviews/:userId
    - POST /reviews/:userId
    - PUT /reviews/:reviewId
    - DELETE /reviews/:reviewId
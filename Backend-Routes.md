# HTML
* GET / StaticPagesController#root
# API Endpoints
## users
* GET /api/users - returns the user account information
* POST /api/users - sign up
## session
* POST /api/session - log in
* DELETE /api/session - log out
## products
* GET /api/products - returns relevant products (filtered by data/params)
* GET /api/products/:id - returns product
* POST /api/products - creates a product
* PATCH /api/products/:id - edit a product
* DELETE /api/products/:id - remove a product
## feedback
POST /api/users/:user_id/feedback - shows feedback for a user
DELETE /api/users/:user_id/feedback - deletes feedback for a user

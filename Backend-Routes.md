# HTML

* `GET /` StaticPagesController#root
# API Endpoints

## users
* `GET /api/users/:id` - user show page
* `POST /api/users` - sign up page

## session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## shops
* `GET /api/shops` - return searched shop
* `POST /api/shops` - create a new shop
* `GET /api/shops/:id` - returns a shop
* `PATCH /api/shops/:id` - edit a shop
* `DELETE /api/shops/:id` - remove a shop

## reviews 

* `GET /api/products/:id/reviews` - return all reviews for a product 
* `POST /api/products/:id/reviews` - create a new review; need to be logged in
* `PATCH /api/reviews/:id` - edit a review; need to be logged in
* `DELETE /api/reviews/:id` - remove a review; need to be logged in

## 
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

## products 
* `GET /api/products` - returns relevant products (filtered by data/params)
* `GET /api/products/:id` - returns product
* `POST /api/users/:user_id/products` - create a product; need to be logged in
* `PATCH /api/users/:user_id/products/:id` - edit a product; need to be logged in
* `DELETE /api/users/:user_id/products/:id` - remove a product; need to be logged in

## shopping cart items
* `GET /api/shopping_cart_items` - return all items in shopping cart
* `POST /api/shopping_cart_items` - create a shopping cart item (adding to a cart)
* `PATCH /api/shopping_cart_items/:id` - edit a shopping cart item
* `DELETE /api/shopping_cart_items/:id` - remove a shopping cart item
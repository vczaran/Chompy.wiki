# Backend Routes

## HTML

* `GET /`

## API Endpoints

### `users`

* `GET /api/users/:id` - returns user information
* `POST /api/users` - sign up

### `session`

* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `products`

* `GET /api/products` - returns all products
* `GET /api/products/:id` - returns a single product and its information

### `cart_items`

* `GET /api/cart_items` - returns cart information
* `POST /api/cart_items` - add item to cart
* `PATCH /api/cart_items/:id` - update cart
* `DELETE /api/cart_items/:id` - remove item from cart

### `reviews`

* `POST /api/reviews` - submit review
* `PATCH /api/reviews/:id` - edit review
* `DELETE /api/reviews/:id` - delete review


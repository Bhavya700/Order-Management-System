# Order Management System

## Description of task:
Using Java + Spring, develop a REST API for managing orders in an online store. 
The system should allow creating, viewing, updating, and deleting orders, as well as storing information about users and products. 
The code should follow best practices (validation, testing, documentation, logging, etc.)

## Functional requirements:
### Users:
* Create a new user (registration).
* Get information about the user.
* Delete a user.
### Products:
* Add a new product.
* Get a list of products.
* Delete a product.
### Orders:
* Create a new order (the user selects products, their quantity).
* Get order details by identifier.
* Cancel an order.
* Get a list of all orders for a specific user.
### Additionally: 
* Configure security.
* Use Docker.
* Add caching.

## Testing User endpoints
### Create a new user (registration).
POST `http://localhost:8080/users`
JSON
`{
  "email": "artem@example.com",
  "name": "Bhavya Patel"
}`

### Get information about the user.
GET `http://localhost:8080/users/11`


### Delete a user.
DELETE `http://localhost:8080/users/11`

## Testing Products endpoints:
### Add a new product.
POST `http://localhost:8080/products`
JSON
`{
  "name": "Iphone 17 Pro",
  "price": 1200.00
}`

### Get a list of products.
GET `http://localhost:8080/products`

### Delete a product.
DELETE `http://localhost:8080/products/22`

## Testing Order endpoints: (previously basic authorization required)
### Create a new order (the user selects products, their quantity).
POST `http://localhost:8080/orders?userId=3`
JSON
`[
  {
    "productId": 9,
    "quantity": 2
  },
  {
    "productId": 6,
    "quantity": 1
  }
]`

### Get order details by identifier.
GET `http://localhost:8080/orders/7`

### Cancel an order.
DELETE `http://localhost:8080/orders/7`
### Get a list of all orders for a specific user.
GET `http://localhost:8080/orders/user/1`

## Additional
Realized documentation of 3 Controllers (UserController, ProductController, OrderController) for Swagger UI 
`http://localhost:8080/swagger-ui.html`

Configure security
Basic authorization is configured, which is necessary for interacting with order requests.
If we try to get information about all user orders without authorization, we will get 401 Unauthorized. After successful authorization, we will be able to receive information.



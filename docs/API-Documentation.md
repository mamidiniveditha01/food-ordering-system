# API Documentation

## Base URL
http://localhost:5000

## 1. Health Check

### GET /api/health
Purpose: Check backend and database connectivity.

Status: Implemented (database connection pending verification).

## 2. Authentication APIs

### POST /api/auth/register
Purpose: Register a new customer or staff member.

Status: Planned.

### POST /api/auth/login
Purpose: Authenticate a user and return a JWT token.

Status: Planned.

## 3. Restaurant APIs

### GET /api/restaurants
Purpose: Retrieve all available restaurants.

Status: Planned.

### GET /api/restaurants/:id
Purpose: Retrieve restaurant details.

Status: Planned.

## 4. Menu APIs

### GET /api/restaurants/:id/menu
Purpose: Retrieve restaurant menu categories and items.

Status: Planned.

### POST /api/menu-items
Purpose: Add a menu item (restaurant staff only).

Status: Planned.

### PATCH /api/menu-items/:id
Purpose: Update menu item details or availability.

Status: Planned.

## 5. Order APIs

### POST /api/orders
Purpose: Place a customer order.

Status: Planned.

### GET /api/orders/my-orders
Purpose: Retrieve the authenticated customer's order history.

Status: Planned.

### GET /api/orders/restaurant
Purpose: Retrieve orders received by the staff member's restaurant.

Status: Planned.

### PATCH /api/orders/:id/status
Purpose: Update an order status.

Status: Planned.

## Authentication and Security

- Protected endpoints will use JWT authentication.
- Passwords will be hashed using bcrypt.
- Customers can access only their own orders.
- Restaurant staff can manage orders belonging to their restaurant.
- The backend will calculate order totals using database prices.
- Invalid order status transitions will be rejected.

## Response Format

Successful response example:

{
  "status": "success",
  "message": "Operation completed successfully"
}

Error response example:

{
  "status": "error",
  "message": "An error occurred"
}

Note: Endpoints marked Planned are documentation for intended functionality and are not yet implemented.


# Endpoints

The RentItOut API is organized into various endpoint groups, each serving a specific part of the platform’s functionality. The API follows RESTful conventions, where HTTP methods (GET, POST, PUT, DELETE) perform specific operations on resources.

## Overview of Endpoint Groups

Below is a high-level summary of the core endpoint groups, their routes, and functionalities. For detailed information on each route, click on the links for each endpoint group.

---

### 1. [User Endpoints](link)
**Base Route**: `/api/v1/users`

Handles user registration, authentication, profile management, and admin-specific user operations.

| Method | Route              | Description                                     |
|--------|---------------------|-------------------------------------------------|
| POST   | `/login`           | User login and token generation                 |
| GET    | `/`                | Retrieve a list of all users (Admin only)       |
| GET    | `/id/:id`          | Retrieve limited user info by ID                |
| GET    | `/name/:name`      | Search users by name                            |
| POST   | `/`                | Register a new user                             |
| PUT    | `/:id`             | Update user information                         |
| DELETE | `/:id`             | Delete a user by ID                             |


### 2. [Item Endpoints](link)
**Base Route**: `/api/v1/items`

Supports listing items for rent, searching, and filtering items by category, availability, or user.

| Method | Route                     | Description                                           |
|--------|----------------------------|-------------------------------------------------------|
| POST   | `/`                        | Create a new item listing                             |
| PUT    | `/:item_id`                | Update details of a specific item                     |
| DELETE | `/:item_id`                | Delete an item listing by ID                          |
| GET    | `/:item_id`                | Retrieve details for a specific item                  |
| GET    | `/`                        | Retrieve all item listings                            |
| GET    | `/category/:category`      | Retrieve items filtered by category                   |
| GET    | `/user/:user_id`           | Retrieve all items listed by a specific user          |
| GET    | `/available`               | Retrieve all available items for rent                 |
| GET    | `/search`                  | Search items by name or description                   |

---

### 3. [Rental Endpoints](link)
**Base Route**: `/api/v1/rentals`

Manages the rental lifecycle, including creation, extension, completion, and cancellation of rentals.

| Method | Route                     | Description                                           |
|--------|----------------------------|-------------------------------------------------------|
| POST   | `/`                        | Create a new rental                                   |
| GET    | `/admin`                   | Retrieve all rentals (Admin only)                     |
| GET    | `/user/:userId`            | View rental history for a specific user               |
| PUT    | `/:rentalId/complete`      | Mark a rental as complete                             |
| PUT    | `/:rentalId/extend`        | Extend an ongoing rental                              |
| PUT    | `/:rentalId/cancel`        | Cancel a rental                                       |
| GET    | `/:rentalId`               | View details for a specific rental                    |

### 4. [Payment Endpoints](link)
**Base Route**: `/api/v1/rentals/payments`

Facilitates rental payments, including initialization, processing, refunds, and revenue tracking.

| Method | Route                            | Description                                           |
|--------|-----------------------------------|-------------------------------------------------------|
| POST   | `/:rentalId/pay`                 | Initialize a payment for a rental                     |
| PUT    | `/:rentalId/payments/:paymentId/process` | Process a specific payment                  |
| PUT    | `/:rentalId/payments/:paymentId/refund`  | Process a refund for a specific payment     |
| GET    | `/:rentalId/payments`            | View payment details for a specific rental            |
| GET    | `/admin/payments`                | View all payments (Admin only)                        |
| GET    | `/admin/revenues`                | View platform revenue information (Admin only)        |

### 5. [Review Endpoints](link)
**Base Route**: `/api/v1/reviews`

Allows users to leave and manage reviews on rented items, supporting transparency and trust within the platform.

| Method | Route                     | Description                                           |
|--------|----------------------------|-------------------------------------------------------|
| POST   | `/`                        | Add a review for an item                              |
| PUT    | `/:review_id`              | Update a specific review                              |
| GET    | `/:item_id`                | Retrieve all reviews for a specific item              |
| DELETE | `/:review_id`              | Delete a review by ID                                 |

### 6. [Logistics Endpoints](link)
**Base Route**: `/api/v1/logistics`

Manages delivery and pickup logistics, allowing users flexibility in how they exchange items.

| Method | Route                     | Description                                           |
|--------|----------------------------|-------------------------------------------------------|
| POST   | `/`                        | Create logistics details for a rental                 |
| PUT    | `/:rental_id`              | Update logistics for a rental                         |
| DELETE | `/:rental_id`              | Delete logistics details for a rental                 |
| GET    | `/:rental_id`              | Retrieve logistics for a specific rental              |
| GET    | `/`                        | Retrieve all logistics details (Admin only)           |

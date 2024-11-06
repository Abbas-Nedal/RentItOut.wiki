# Features Overview

RentItOut’s backend API offers a complete suite of features, ensuring secure, flexible rentals and a smooth experience for users. This overview breaks down each core component, linking them to the project’s routes and describing how each piece supports RentItOut's goals.

---

## Core Features

### 1. User Management and Authentication
RentItOut’s user management system ensures secure access with role-based permissions:
- **JWT Authentication**: Secure login and access through JSON Web Tokens, managing sessions and authorizations.
- **User Role Management**: Different roles, such as admin and regular users, with access restrictions.
- **User CRUD Operations**: Endpoints for user creation, viewing, updating, and deletion.
  - **Routes**:
    - `POST /api/v1/users/login` – User login
    - `GET /api/v1/users` – Retrieve basic user info
    - `POST /api/v1/users` – Create a new user
    - `PUT /api/v1/users/:id` – Update a user
    - `DELETE /api/v1/users/:id` – Delete a user

### 2. Item Listings and Search
Users can list items for rent and search across categories, descriptions, and user profiles:
- **Item Listing**: Post, update, and delete item listings.
- **Search and Filter**: Search items by name, category, availability, or user ownership.
  - **Routes**:
    - `GET /api/v1/items/search` – Search items by name or description
    - `POST /api/v1/items` – Add a new item
    - `PUT /api/v1/items/:item_id` – Update an item
    - `DELETE /api/v1/items/:item_id` – Remove an item

### 3. Rental Management
Flexible rental options with customized pricing, durations, and extensions:
- **Rental Creation and Management**: Users can create, view, extend, and cancel rentals.
- **Detailed Rental History**: Users can view their rental history and individual rental details.
  - **Routes**:
    - `POST /api/v1/rentals` – Create a new rental
    - `GET /api/v1/rentals/user/:userId` – View rental history for a user
    - `PUT /api/v1/rentals/:rentalId/extend` – Extend a rental period
    - `PUT /api/v1/rentals/:rentalId/cancel` – Cancel a rental

### 4. Payment Processing and Financial Management
Supports secure payment processing, refunds, and revenue tracking for administrators:
- **Payment Initialization and Processing**: Users can initiate payments, complete them, or request refunds.
- **Admin Financial Overview**: Revenue and payment summaries for admins.
  - **Routes**:
    - `POST /api/v1/rentals/:rentalId/pay` – Initialize payment
    - `PUT /api/v1/rentals/:rentalId/payments/:paymentId/process` – Process a payment
    - `PUT /api/v1/rentals/:rentalId/payments/:paymentId/refund` – Process a refund
    - `GET /api/v1/rentals/:rentalId/payments` – View payment details for a rental

### 5. Trust and Review System
Promoting safe and reliable transactions through user feedback:
- **Reviews and Ratings**: Users can post reviews for items and update or delete their feedback as needed.
  - **Routes**:
    - `POST /api/v1/reviews` – Add a review for an item
    - `PUT /api/v1/reviews/:review_id` – Update a review
    - `GET /api/v1/reviews/:item_id` – View reviews for a specific item
    - `DELETE /api/v1/reviews/:review_id` – Delete a review

### 6. Logistics and Delivery
Logistics support for arranging deliveries or pickups to facilitate smooth item exchanges:
- **Logistic Management**: Create, update, and view logistics details for each rental.
  - **Routes**:
    - `POST /api/v1/logistics` – Create logistics information
    - `PUT /api/v1/logistics/:rental_id` – Update logistics for a rental
    - `GET /api/v1/logistics/:rental_id` – Retrieve logistics details for a rental

---

## Additional Supporting Features

- **Email Notifications**: Automatically send notifications to users for key actions, such as rental confirmations and updates, using `nodemailer`.
- **Comprehensive Logging**: `Winston` is used for tracking errors and system events, enabling efficient debugging.
- **API Documentation**: Interactive documentation through `Swagger` for easy testing and endpoint transparency.
- **Environment Management**: `dotenv` for handling sensitive environment variables, keeping configuration details secure.

---

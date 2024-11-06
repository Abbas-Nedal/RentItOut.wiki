Here’s a consistent and organized version for your GitHub Wiki:

---

# RentItOut API Documentation

## Overview
The `RentItOut` API provides endpoints for managing rentals and related actions, including user and admin functionalities.

---

## Table of Contents

1. **Introduction**
2. **Authentication**
3. **Error Handling**
4. **Endpoints**
   - **Rentals**
   - **Admin**
   - **Listings**

---

## 1. Introduction

This API allows users to manage item rentals, with actions like creating, extending, completing, and canceling rentals.

---

## 2. Authentication

All endpoints require **JWT authentication**. Pass the token in the headers:

```
Authorization: Bearer <token>
```

---

## 3. Error Handling

Error handling follows standardized conventions to improve debugging and maintain consistency across responses:

- **`handleError` Method:** Used to standardize error responses.
- **HTTP Status Codes:** Consistent usage, e.g., `400` for bad requests, `404` for not found, and `500` for server errors.
- **Error Messages:** Predefined constants are used for clarity and consistency.

**Example Usage:**
```javascript
handleError(res, 400, ERROR_MESSAGES.REQUIRED_FIELDS);
```

**Example Response:**
```json
{
  "error": "All required fields must be provided"
}
```

---

## 4. Endpoints

### A. Rentals
Endpoints for managing the rental lifecycle, including creating, extending, completing, and canceling rentals.

#### 1. Create Rental
- **Method**: `POST /api/v1/rentals`
- **Description**: Initializes a new rental.
- **Request Body**:
  ```json
  {
    "user_id": 1,
    "item_id": 101,
    "quantity": 2,
    "start_date": "2024-11-01",
    "end_date": "2024-11-10",
    "paymentMethod": "credit_card",
    "currency": "USD"
  }
  ```
- **Response**:
  ```json
  {
    "message": "Rental initialized successfully, now you need to init payment",
    "rental": {
      "id": 1001,
      "item_name": "Camera",
      "quantity": 2,
      "start_date": "2024-11-01",
      "end_date": "2024-11-10",
      "insurance_fee": 5.00,
      "total_price": 105.00,
      "status": "pending"
    },
    "redirectTo": "POST /api/v1/rentals/1001/pay",
    "body": {
      "amount": 105.00,
      "paymentMethod": "credit_card",
      "currency": "USD"
    }
  }
  ```

#### 2. View Rental History for a User
- **Method**: `GET /api/v1/rentals/user/{userId}`
- **Description**: Retrieves rental history for a specific user.
- **Response**:
  ```json
  {
    "rentals": [
      {
        "id": 1001,
        "status": "completed",
        "start_date": "2024-10-01",
        "end_date": "2024-10-10",
        "total_price": 105.00
      },
      {
        "id": 1002,
        "status": "cancelled",
        "start_date": "2024-11-05",
        "end_date": "2024-11-15",
        "total_price": 75.00
      }
    ]
  }
  ```

#### 3. Complete Rental
- **Method**: `PUT /api/v1/rentals/{rentalId}/complete`
- **Description**: Marks a rental as completed.
- **Response**:
  ```json
  {
    "message": "Rental completed successfully"
  }
  ```

#### 4. Cancel Rental
- **Method**: `PUT /api/v1/rentals/{rentalId}/cancel`
- **Description**: Cancels an active rental.
- **Response**:
  ```json
  {
    "message": "Rental cancelled successfully",
    "redirectTo": "PUT /api/v1/rentals/1002/payments/123/refund"
  }
  ```

#### 5. Extend Rental
- **Method**: `PUT /api/v1/rentals/{rentalId}/extend`
- **Description**: Extends the rental period.
- **Request Body**:
  ```json
  {
    "end_date": "2024-11-20"
  }
  ```
- **Response**:
  ```json
  {
    "message": "Rental extended",
    "new_end_date": "2024-11-20"
  }
  ```

---

### B. Admin
Admin endpoints for managing all rentals and viewing listings.

#### 1. View All Rentals (Admin Only)
- **Method**: `GET /api/v1/rentals/admin`
- **Description**: Returns a list of all rentals. Restricted to admin access.
- **Response**:
  ```json
  {
    "rentals": [
      {
        "id": 123,
        "user_id": 456,
        "item_id": 45,
        "status": "completed",
        ...
      },
      ...
    ]
  }
  ```

---

### C. Listings

#### 1. View Rental Details
- **Method**: `GET /api/v1/rentals/{rentalId}`
- **Description**: Fetches details of a rental by its unique `rentalId`.
- **Response**:
  ```json
  {
    "rental": {
      "id": 123,
      "item_id": 45,
      "quantity": 2,
      "start_date": "2024-11-01",
      "end_date": "2024-11-05",
      ...
    }
  }
  ```

#### 2. View Rental History (User)
- **Method**: `GET /api/v1/rentals/user/{userId}`
- **Description**: Retrieves the rental history of a user by their `userId`.
- **Optional Request Body**:
  - **`status`** (string): Filter by rental status (e.g., `"active"`, `"completed"`, `"cancelled"`).
- **Response**:
  ```json
  {
    "rentals": [
      {
        "id": 123,
        "item_id": 45,
        "status": "completed",
        ...
      },
      ...
    ]
  }
  ```

---
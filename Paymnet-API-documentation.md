## Payment API Documentation

### Overview
The `Payment` API allows managing payments related to rentals.
---

## Table of Contents

1. **Introduction**
2. **Authentication**
3. **Error Handling**
4. **Endpoints**
   - Payments
   - Admin
   - User Payments
   - Revenues

---

## 1. Introduction

This API enables the management of payments for rentals, like initializing a payment, processing a payment, issuing a refund, and viewing payment history for both users and admins.

---

## 2. Authentication

All endpoints require **JWT authentication**. Tokens should be passed in the headers as follows:

```
Authorization: Bearer <token>
```

---

## 3. Error Handling

Errors are standardized using the following conventions:

- **handleError method**: Used to standardize error handling.
- **HTTP Status Codes**: Use standard HTTP error codes, such as 400 (bad request), 404 (not found), and 500 (server errors).
- **Error Messages**: Consistent error messages to inform the caller of the issue.

Example:
```
handleError(res, 400, ERROR_MESSAGES.REQUIRED_FIELDS);
```

```json
{
  "error": "All required fields must be provided"
}
```

---

## 4. Endpoints

### A. Payments
Handles payment operations for rentals.

#### 1. Initialize Payment
- **Method**: `POST /api/v1/rentals/:rentalId/pay`
- **Description**: Initializes a new payment for a rental.
- **Request:**
  ```json
  {
    "amount": 100.00,
    "paymentMethod": "credit_card",
    "currency": "USD"
  }
  ```
- **Response:**
  ```json
  {
    "message": "Payment initialized",
    "paymentId": 12345,
    "redirectTo": "PUT /api/v1/rentals/1/payments/12345/process",
    "body": {
      "amount": 100.00,
      "currency": "USD"
    }
  }
  ```

#### 2. Process Payment
- **Method**: `PUT /api/v1/rentals/:rentalId/payments/:paymentId/process`
- **Description**: Processes an initialized payment.
- **Request:**
  ```json
  {
    "amount": 100.00,
    "currency": "USD"
  }
  ```
- **Response:**
  ```json
  {
    "message": "Payment processed successfully",
    "redirectTo": "POST /api/v1/logistics/",
    "body": {
      "rentalId": 1,
      "pickup_location": "location",
      "delivery_option": "pickup"
    }
  }
  ```

#### 3. Process Refund
- **Method**: `PUT /api/v1/rentals/:rentalId/payments/:paymentId/refund`
- **Description**: Issues a refund for a canceled rental payment.
- **Request:**
  ```json
  {
    "status": "paid"
  }
  ```
- **Response:**
  ```json
  {
    "message": "Refund processed successfully"
  }
  ```

#### 4. View Payment Details
- **Method**: `GET /api/v1/rentals/:rentalId/payments`
- **Description**: Fetches details of a payment for a specific rental.
- **Response:**
  ```json
  {
    "payment": {
      "id": 12345,
      "amount": 100.00,
      "payment_method": "credit_card",
      "status": "paid",
      "payment_date": "2024-11-01"
    }
  }
  ```

#### 5. View All Payments (Admin Only)
- **Method**: `GET /api/v1/admin/payments`
- **Description**: Returns a list of all payments.
- **Response:**
  ```json
  {
    "payments": [
      {
        "id": 12345,
        "amount": 100.00,
        "user_id": 456,
        "rental_id": 1,
        "status": "paid",
        "payment_date": "2024-11-01"
      }
    ]
  }
  ```

#### 6. View Revenues (Admin Only)
- **Method**: `GET /api/v1/admin/revenues`
- **Description**: Retrieves the total revenues from all completed payments.
- **Response:**
  ```json
  {
    "revenues": 5000.00
  }
  ```

#### 7. View All Payments for a User
- **Method**: `GET /api/v1/user/:userId/payments`
- **Description**: Retrieves all payments made by a specific user.
- **Response:**
  ```json
  {
    "payments": [
      {
        "id": 12345,
        "amount": 100.00,
        "payment_method": "credit_card",
        "status": "paid",
        "payment_date": "2024-11-01"
      }
    ]
  }
  ```

---
# API Endpoints Implementation

As part of the *RentItOut* project, I developed and managed key API endpoints for user management, including account creation, login, updating, and deletion. Each endpoint is designed with security, authorization, and validation in mind.

## User Management Endpoints

The API provides several key endpoints:
- **User Login**: The login endpoint allows users to authenticate by calling `POST /login`, where the controller manages the login process.
- **Get User Information**: 
  - Calling `GET /` retrieves basic user data, while `GET /id/:id` and `GET /name/:name` allow fetching user details by ID or name.
  - These endpoints return limited user information (e.g., name, address, phone number) for non-admin users.
- **Create User**: The endpoint `POST /` allows creating a new user. It includes validation to ensure only valid data (such as name, email, and password format) is accepted.
  
To enhance security, **authentication** middleware (`authenticateToken`) is added after login to restrict access. Additionally, **authorization** middleware enforces role-based restrictions:
- **Admin-only Access**: Certain endpoints are accessible only to admin users:
  - `GET /all-info` retrieves complete user data, while `GET /all-info/name/:name` and `GET /all-info/id/:id` allow admins to search by name or ID and view all user details (except passwords).
  
Endpoints for updating and deleting users are also included, with `PUT /:id` allowing user updates and `DELETE /:id` allowing account deletions.

# User Authentication and Authorization

To ensure secure data access, I implemented user authentication using JSON Web Tokens (JWT) and role-based authorization:

## Authentication
- **Token-based Authentication**: JWT is used to authenticate users, allowing only authorized users to access or modify profile information.

## Authorization
- **Role-based Access Control**: Admin users are granted additional permissions, enabling them to access detailed user data, while regular users can only access limited information.
  - **Regular Users**: Can view other users’ limited profile details (such as name, address, phone number).
  - **Admin Users**: Access to full user information (excluding sensitive data like passwords), enabling management tasks.

Together, this authentication and authorization structure ensures data security and controlled access based on user roles.

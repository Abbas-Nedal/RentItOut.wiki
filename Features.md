# Features


## Core Features

- **User Authentication and Security**
  - *jsonwebtoken*: Implements JWTs (JSON Web Tokens) for secure, token-based user authentication.
  - *bcrypt*: Used for securely hashing user passwords, protecting user data.

- **Environment Management**
  - *dotenv*: Loads environment variables from a `.env` file, ensuring secure handling of sensitive configuration details.

- **Email Notifications**
  - *nodemailer*: Configures and sends email notifications for actions like account activation, rental confirmations, and reminders.

- **Logging**
  - *winston*: Provides flexible logging, helping with error tracking and debugging across various application environments.

## Backend and Infrastructure Features

- **Database Management** 
  - **MySQL**: Efficient storage and management of user, rental, and transaction data.
  - **AWS**: Scalable and secure database hosting with Amazon RDS.

- **Containerized Deployment**
  - **Docker**: Containerizes the application for consistent performance across different environments.

- **Comprehensive API Documentation**
  - **Swagger**: Provides an interactive API documentation interface, simplifying testing and improving transparency for developers.

# Home / Overview

## Welcome to the RentItOut API Project

**Project Name**: RentItOut  
**Goal**: Build a secure, scalable backend API for RentItOut, a peer-to-peer rental platform designed to encourage resource sharing by enabling users to rent items they rarely use, such as tools, sports equipment, and electronics. This backend API supports key features to facilitate secure, flexible rentals within a circular economy framework.

---

## Purpose

RentItOut aims to reduce unnecessary purchases by providing a platform where users can rent items they only occasionally need. This approach fosters sustainable consumption and connects users locally to share resources. Key benefits of RentItOut include:

- **Promoting sustainability** by encouraging item sharing.
- **Reducing waste** associated with rarely used goods.
- **Creating community connections** through local item exchanges.

---

## Features Overview

RentItOut provides a range of features to create a reliable and user-friendly rental platform:

- **Item Listings**: Users can list various items across categories like tools, sports equipment, and electronics.
- **Rental Management and Pricing**: Flexible rental options with customizable pricing models.
- **User Authentication**: Secure user access with JWT-based authentication and role-based permissions.
- **Trust and Verification**: User reviews and ratings to promote safe, reliable transactions.
- **Logistics**: Support for delivery and in-person pickup, enhancing item exchange flexibility.
- **Automatic API Documentation**: Comprehensive, interactive API documentation via Swagger for easy testing and integration.

---

## Technologies Used

This project leverages several key technologies to ensure performance, security, and ease of deployment:

- **Node.js & Express.js**: Core runtime environment and framework for handling HTTP requests.
- **MySQL (hosted on AWS RDS)**: Structured data storage for user, item, and rental information.
- **AWS**: Reliable, scalable cloud hosting for MySQL.
- **Docker**: Containerization tool for consistent deployments across environments.
- **Winston**: Advanced logging for tracking API requests and system events.
- **Swagger**: Interactive documentation tool, generating real-time API documentation.

### Additional Libraries:
- `body-parser`: Parses incoming request bodies in JSON format.
- `express-validator`: Ensures data validation in requests.
- `jsonwebtoken`: Manages user authentication through JSON Web Tokens (JWT).
- `nodemailer`: Facilitates email notifications.
- `dotenv`: Manages environment variables securely.

---

## Setup Instructions

To get started with RentItOut API locally, follow these steps:

1. **Clone the repository**:
   ```
   git clone https://github.com/Abbas-Nedal/RentItOut.git
   ```
2. **Install dependencies**:
   ```
   npm install
   ```
3. **Run the application**:
   ```
   npm start
   ```
4. **Access API Documentation**:
   ```
   See documentation: http://localhost:3000/api-docs
   ```

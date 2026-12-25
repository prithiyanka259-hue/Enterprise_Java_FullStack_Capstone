Spring Security JWT Authentication

A secure REST API project built using Java 17, Spring Boot 4, Spring Security, and JSON Web Tokens (JWT).

Project Overview

This project implements JWT-based authentication and authorization with user registration, login, and protected REST API endpoints.

Technologies Used

- Java 17
- Spring Boot 4
- Spring Security
- Spring Data JPA
- MySQL
- JWT (JSON Web Token)
- BCrypt Password Encryption
- Maven
- Postman

Features

- User registration
- User login
- Password encryption using BCrypt
- JWT token generation and validation
- Stateless authentication
- Protected REST API endpoints
- Custom JSON authentication error responses

API Endpoints

Method| Endpoint| Description
POST| "/api/auth/register"| Register a new user
POST| "/api/auth/login"| Authenticate and receive JWT
GET| "/api/user/profile"| Access protected user profile

Running the Project

1. Install Java 17 and MySQL.
2. Create a MySQL database named "capstone_db".
3. Configure your database credentials and JWT secret in "src/main/resources/application.properties".
4. Run the application:

mvn spring-boot:run

The application runs at "http://localhost:8080".

Postman Testing

The Postman collection is available at:

"postman/JWT_Authentication_Collection.json"

Import the collection into Postman. Test registration and login first. Copy the JWT returned by the login API into the "jwt_token" collection variable before testing the protected profile endpoint.

Security Note

Database credentials and JWT secrets are kept in the local "application.properties" file and are not included in this public repository. Configure your own values before running the application.

Author

Prithiyanka M
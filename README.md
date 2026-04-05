# E-Commerce Monolith

This repository contains the Monolithic implementation of an E-Commerce Order Management System.

## Architecture
The system is built as a single deployable unit utilizing Spring Boot and follows a traditional monolithic architecture. It handles:
- **Customers**: Registration and management of user profiles.
- **Products**: Catalog of items available for purchase.
- **Orders & Order Items**: Placement, viewing, and state management of orders.

## Technology Stack
- Java / Spring Boot
- Spring Web (REST)
- Spring Data JPA
- MySQL
- MapStruct mapping
- Maven

## How to Run
1. Ensure MySQL is running on your machine.
2. Update the `application.properties` with your database credentials.
3. Run the application from your IDE (e.g., executing `EcommerceMonolithApplication.java`) or use `mvn spring-boot:run`.

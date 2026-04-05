# E-Commerce Microservices

This repository contains the Microservices implementation of an E-Commerce Order Management System. 

## Architecture
The system consists of several specialized spring boot services:
- **Config Server**: Centralized configuration management.
- **Eureka Server**: Service registry and discovery.
- **API Gateway**: Edge service for routing requests.
- **Customer Service**: Manages customer data.
- **Product Service**: Manages product catalog.
- **Order Service**: Handles order placement and tracking.

## Technology Stack
- Java / Spring Boot
- Spring Cloud (Eureka, Config, API Gateway)
- RESTful APIs
- Maven

## How to Run
Start the services in the following order to ensure proper registration and configuration:
1. `config-server`
2. `eureka-server`
3. `api-gateway`
4. Core business services (`customer-service`, `product-service`, `order-service`)

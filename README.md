# Spring Boot MySQL API Demo

This is a simple Spring Boot REST API that demonstrates CRUD operations using MySQL database.

## Prerequisites

- Java 17 or higher
- MySQL Server
- Maven

## Database Setup

1. Create a MySQL database named `demo_db`:
```sql
CREATE DATABASE demo_db;
```

2. Update the database configuration in `src/main/resources/application.properties` with your MySQL credentials:
```properties
spring.datasource.username=your_username
spring.datasource.password=your_password
```

## Running the Application

1. Build the project:
```bash
mvn clean install
```

2. Run the application:
```bash
mvn spring-boot:run
```

The application will start on port 8080.

## API Endpoints

The following REST endpoints are available:

- GET `/api/products` - Get all products
- GET `/api/products/{id}` - Get a product by ID
- POST `/api/products` - Create a new product
- PUT `/api/products/{id}` - Update an existing product
- DELETE `/api/products/{id}` - Delete a product

### Example Product JSON

```json
{
    "name": "Example Product",
    "description": "This is an example product",
    "price": 99.99
}
```# FirstAISpringBoot

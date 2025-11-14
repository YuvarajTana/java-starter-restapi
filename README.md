# Java Starter REST API

A simple Spring Boot REST API starter project with CRUD operations for user management.

## Prerequisites

- Java 17 or higher
- Maven 3.6+

## Project Structure

```
java-starter-restapi/
├── src/
│   ├── main/
│   │   ├── java/com/example/api/
│   │   │   ├── Application.java          # Main Spring Boot application
│   │   │   ├── controller/
│   │   │   │   └── UserController.java   # REST API endpoints
│   │   │   ├── model/
│   │   │   │   └── User.java             # User data model
│   │   │   └── service/
│   │   │       └── UserService.java      # Business logic
│   │   └── resources/
│   │       └── application.properties    # Configuration
│   └── test/
└── pom.xml                               # Maven dependencies
```

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd java-starter-restapi
```

### 2. Run the application

```bash
# Using Maven
mvn spring-boot:run

# Or build and run the JAR
mvn clean package
java -jar target/java-starter-restapi-1.0.0.jar
```

The API will start on `http://localhost:8080`

### 3. Test the API

Health check:
```bash
curl http://localhost:8080/api/users/health
```

## API Endpoints

| Method | Endpoint | Description | Request Body |
|--------|----------|-------------|--------------|
| GET | `/api/users` | Get all users | - |
| GET | `/api/users/{id}` | Get user by ID | - |
| POST | `/api/users` | Create new user | `{"name": "string", "email": "string"}` |
| PUT | `/api/users/{id}` | Update user | `{"name": "string", "email": "string"}` |
| DELETE | `/api/users/{id}` | Delete user | - |
| GET | `/api/users/health` | Health check | - |

## API Examples

### Get all users
```bash
curl http://localhost:8080/api/users
```

### Get user by ID
```bash
curl http://localhost:8080/api/users/1
```

### Create a new user
```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice Johnson", "email": "alice@example.com"}'
```

### Update a user
```bash
curl -X PUT http://localhost:8080/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{"name": "John Updated", "email": "john.updated@example.com"}'
```

### Delete a user
```bash
curl -X DELETE http://localhost:8080/api/users/1
```

## Features

- RESTful API design
- CRUD operations (Create, Read, Update, Delete)
- Input validation
- CORS enabled for frontend integration
- In-memory data storage (can be extended to database)
- Error handling
- Clean architecture with Controller-Service-Model layers

## Technologies Used

- Spring Boot 3.2.0
- Spring Web
- Spring Validation
- Maven
- Java 17

## Next Steps

- Add database integration (H2, PostgreSQL, MySQL)
- Implement authentication and authorization
- Add unit and integration tests
- Add API documentation with Swagger/OpenAPI
- Implement pagination and filtering
- Add logging and monitoring

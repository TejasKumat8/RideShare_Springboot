# RideShare Backend

A mini Ride Sharing backend built with Spring Boot, MongoDB, and JWT Authentication.

## Technologies Used

- Spring Boot 3.2.0
- MongoDB
- JWT Authentication
- Jakarta Validation
- Spring Security
- BCrypt Password Encoding

## Project Structure

```
src/main/java/org/example/rideshare/
├── model/              (User, Ride entities)
├── repository/         (MongoDB repositories)
├── service/            (Business logic)
├── controller/         (REST endpoints)
├── config/             (Security, JWT filter)
├── dto/                (Request/Response objects)
├── exception/          (Custom exceptions, global handler)
└── util/               (JWT utility)
```

## Setup

1. Install MongoDB and ensure it's running on `localhost:27017`
2. Build the project: `mvn clean install`
3. Run the application: `mvn spring-boot:run`
4. Application runs on `http://localhost:8081`

## API Endpoints

### Authentication (Public)

#### Register User
```bash
POST /api/auth/register
Content-Type: application/json

{
  "username": "john",
  "password": "1234",
  "role": "ROLE_USER"
}
```

#### Register Driver
```bash
POST /api/auth/register
Content-Type: application/json

{
  "username": "driver1",
  "password": "abcd",
  "role": "ROLE_DRIVER"
}
```

#### Login
```bash
POST /api/auth/login
Content-Type: application/json

{
  "username": "john",
  "password": "1234"
}
```

### Ride Operations

#### Request a Ride (USER only)
```bash
POST /api/v1/rides
Authorization: Bearer <token>
Content-Type: application/json

{
  "pickupLocation": "Koramangala",
  "dropLocation": "Indiranagar"
}
```

#### View My Rides (USER only)
```bash
GET /api/v1/user/rides
Authorization: Bearer <token>
```

#### View Pending Ride Requests (DRIVER only)
```bash
GET /api/v1/driver/rides/requests
Authorization: Bearer <token>
```

#### Accept a Ride (DRIVER only)
```bash
POST /api/v1/driver/rides/{rideId}/accept
Authorization: Bearer <token>
```

#### Complete a Ride (USER or DRIVER)
```bash
POST /api/v1/rides/{rideId}/complete
Authorization: Bearer <token>
```

## CURL Testing Examples

### 1. Register a User
```bash
curl -X POST http://localhost:8081/api/auth/register \
-H "Content-Type: application/json" \
-d "{\"username\":\"john\",\"password\":\"1234\",\"role\":\"ROLE_USER\"}"
```

### 2. Register a Driver
```bash
curl -X POST http://localhost:8081/api/auth/register \
-H "Content-Type: application/json" \
-d "{\"username\":\"driver1\",\"password\":\"abcd\",\"role\":\"ROLE_DRIVER\"}"
```

### 3. Login
```bash
curl -X POST http://localhost:8081/api/auth/login \
-H "Content-Type: application/json" \
-d "{\"username\":\"john\",\"password\":\"1234\"}"
```

### 4. Request a Ride
```bash
curl -X POST http://localhost:8081/api/v1/rides \
-H "Authorization: Bearer <token>" \
-H "Content-Type: application/json" \
-d "{\"pickupLocation\":\"Koramangala\",\"dropLocation\":\"Indiranagar\"}"
```

### 5. View Pending Rides (Driver)
```bash
curl -X GET http://localhost:8081/api/v1/driver/rides/requests \
-H "Authorization: Bearer <token>"
```

### 6. Accept a Ride (Driver)
```bash
curl -X POST http://localhost:8081/api/v1/driver/rides/{rideId}/accept \
-H "Authorization: Bearer <token>"
```

### 7. Complete a Ride
```bash
curl -X POST http://localhost:8081/api/v1/rides/{rideId}/complete \
-H "Authorization: Bearer <token>"
```

### 8. View My Rides (User)
```bash
curl -X GET http://localhost:8081/api/v1/user/rides \
-H "Authorization: Bearer <token>"
```

## Features

- User registration and login with JWT tokens
- Role-based access control (ROLE_USER, ROLE_DRIVER)
- Password encryption using BCrypt
- Request, accept, and complete ride workflows
- Input validation with Jakarta Bean Validation
- Global exception handling
- MongoDB integration

## Entities

### User
- id: String
- username: String
- password: String (BCrypt encoded)
- role: String (ROLE_USER or ROLE_DRIVER)

### Ride
- id: String
- userId: String (passenger)
- driverId: String (driver, nullable)
- pickupLocation: String
- dropLocation: String
- status: String (REQUESTED, ACCEPTED, COMPLETED)
- createdAt: Date

## Security

- JWT-based authentication
- Stateless session management
- Role-based endpoint protection
- BCrypt password hashing
- Token expiration: 24 hours

# Vehicle Service Booking Microservices Platform

A full-stack microservices-based vehicle service booking platform developed using Java Spring Boot and React. The platform enables users to manage vehicles, schedule service appointments, and track booking status through secure REST APIs and modular backend services.

---

## Features

### User Features
- User Registration & Login
- JWT-based Authentication
- Add & Manage Vehicles
- Book Vehicle Service Appointments
- Track Booking Status
- View Service History

### Admin Features
- Manage Service Requests
- Update Booking Status
- Monitor Customer Appointments

---

## Microservices Architecture

The backend is structured into modular microservices:

### Auth Service
Handles:
- User Authentication
- JWT Token Generation
- User Registration/Login

### Vehicle Service
Handles:
- Vehicle Management
- Vehicle CRUD Operations
- Vehicle Information Retrieval

### Booking Service
Handles:
- Service Appointment Booking
- Booking Status Tracking
- Service Workflow Management

---

## Tech Stack

### Backend
- Java
- Spring Boot
- Spring Security
- REST APIs
- JWT Authentication
- Maven

### Frontend
- ReactJS
- Axios
- React Router

### Database
- MySQL / PostgreSQL

### Tools & Technologies
- Git & GitHub
- Swagger/OpenAPI
- Postman
- Docker (Basic)

---

## Project Structure

```bash
vehicle-service-platform/
│
├── auth-service
├── vehicle-service
├── booking-service
├── frontend-react
```

---

## API Endpoints

### Authentication
```http
POST /auth/register
POST /auth/login
```

### Vehicle Management
```http
POST /vehicles
GET /vehicles
PUT /vehicles/{id}
DELETE /vehicles/{id}
```

### Service Booking
```http
POST /bookings
GET /bookings
PUT /bookings/{id}
```

---

## Screenshots

### Login Page
(Add Screenshot)

### Dashboard
(Add Screenshot)

### Booking Management
(Add Screenshot)

---

## Installation & Setup

### Backend

```bash
git clone <repository-url>

cd auth-service
mvn spring-boot:run

cd vehicle-service
mvn spring-boot:run

cd booking-service
mvn spring-boot:run
```

### Frontend

```bash
cd frontend-react
npm install
npm start
```

---

## Future Improvements

- Docker Containerization
- Kafka-based Notifications
- Email Alerts
- Cloud Deployment
- CI/CD Integration
- Admin Analytics Dashboard

---

## Author

Shruti Bhardwaj

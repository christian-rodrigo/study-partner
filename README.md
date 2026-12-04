# Study Partner – Backend

Backend for the Study Partner web application, developed as part of a Bachelor's thesis.

## Tech Stack

- Java 21
- Spring Boot
- Spring Security (JWT)
- Spring Data JPA
- WebSocket and STOMP
- PostgreSQL
- Maven
- Docker and Docker Compose

## Features

- User registration and authentication
- User profile management
- Learning partner discovery
- Weighted matching
- Normalized matching
- Context-sensitive matching
- Real-time messaging
- Learning place management

## Project Structure

```
study-partner-backend/
├── backend/
├── docs/
└── README.md
```

## Running with Docker

### Prerequisites

- Docker
- Docker Compose

### 1. Navigate to the backend directory

```bash
cd backend
```

### 2. Configure the database

Create a `.env` file in the backend directory:

```env
DB_PASSWORD=your_password
```

### 3. Build the backend image

```bash
docker build -t lernpartner-backend .
```

### 4. Start the backend and database

```bash
docker compose up -d
```

The backend is available at:

http://127.0.0.1:8080

### 5. Stop the containers

```bash
docker compose down
```

### 6. Restart the containers

```bash
docker compose up -d
```

### 7. Rebuild after code changes

```bash
docker build -t lernpartner-backend .
docker compose up -d --force-recreate backend
```

## Database

PostgreSQL is used for persistent data storage. A Docker volume ensures that stored data remains available when containers are removed and recreated.

## Communication

- REST API: `http://127.0.0.1:8080/api`
- WebSocket endpoint: `ws://127.0.0.1:8080/ws`
- Authentication: JWT

REST is used for managing application data, while WebSocket and STOMP enable real-time messaging and conversation notifications.

## Team

- Christian Rodrigo
- Ramy Ahmed
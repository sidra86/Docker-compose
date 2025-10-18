# Simple Frontend and Backend Application

This project contains a simple full-stack application with:
- **Backend**: Node.js/Express API server
- **Frontend**: React application
- **Containerization**: Docker and Docker Compose

## Project Structure

```
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   ├── public/
│   └── src/
├── docker-compose.yml
└── README.md
```

## Features

### Backend API
- RESTful API with Express.js
- CORS enabled for cross-origin requests
- Endpoints:
  - `GET /` - Welcome message
  - `GET /api/users` - Get all users
  - `GET /api/users/:id` - Get user by ID
  - `POST /api/users` - Create new user

### Frontend
- React application with modern UI
- User management interface
- Add new users
- View existing users
- Responsive design

## Running the Application

### Prerequisites
- Docker
- Docker Compose

### Quick Start

1. **Build and run with Docker Compose:**
   ```bash
   docker-compose up --build
   ```

2. **Access the applications:**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

### Development Commands

```bash
# Build and start services
docker-compose up --build

# Run in detached mode
docker-compose up -d

# Stop services
docker-compose down

# View logs
docker-compose logs

# Rebuild specific service
docker-compose up --build backend
```

## API Endpoints

- `GET http://localhost:5000/` - API welcome message
- `GET http://localhost:5000/api/users` - Get all users
- `GET http://localhost:5000/api/users/:id` - Get specific user
- `POST http://localhost:5000/api/users` - Create new user

## Docker Services

- **backend**: Node.js API server (port 5000)
- **frontend**: React app served by Nginx (port 3000)

The services communicate through a Docker network and the frontend proxies API requests to the backend.

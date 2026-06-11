# Marginalia

## Project Overview

This is a modern web application built with:
- **Frontend**: Vite with React/TypeScript 
- **Backend**: .NET 10 (C#) Web API
- **Database**: PostgreSQL
- **Infrastructure**: Docker for local development and deployment

## Architecture

The application follows a client-server architecture:

### Frontend Layer
- Built with Vite for fast development experience
- TypeScript for type safety and better developer experience
- Single-page application (SPA) architecture
- API integration with the .NET backend services

### Backend Layer
- RESTful API built on .NET 10
- Database operations using Entity Framework Core with PostgreSQL
- Modular, clean architecture approach
- Authentication and authorization via JWT tokens
- API documentation and testing support

### Infrastructure Layer
- Docker Compose for local development environment setup
- PostgreSQL containerized for consistent database experience
- Frontend and backend services configured for local development and deployment

## Getting Started

### Prerequisites
1. Podman and Podman Compose (or Docker Desktop)
2. .NET 10 SDK
3. Node.js (for Vite frontend)
4. Visual Studio Code or your preferred IDE

### Running the Application with Podman (local development)

This project is configured to run with **Podman** using the same
`docker-compose.yml`. Podman is daemonless and rootless by default, which
makes it a convenient choice for local development.

1. **Install Podman and the Compose provider:**
   ```bash
   # macOS (Homebrew)
   brew install podman podman-compose

   # Fedora / RHEL
   sudo dnf install podman podman-compose

   # Debian / Ubuntu
   sudo apt install podman podman-compose
   ```

2. **Initialize and start the Podman machine** (macOS/Windows only — Linux
   runs Podman natively and can skip this step):
   ```bash
   podman machine init
   podman machine start
   ```

3. **Build and start all services:**
   ```bash
   podman compose up --build
   ```
   > If `podman compose` is not available, use the standalone CLI:
   > `podman-compose up --build`

4. **Access the application:**
   - Frontend: http://localhost:3000
   - API Documentation: http://localhost:8080/swagger
   - PostgreSQL: localhost:5432 (credentials in docker-compose.yml)

5. **Stop and clean up:**
   ```bash
   podman compose down          # stop containers
   podman compose down -v       # also remove the postgres volume
   ```

> **Using Docker instead?** The same file works with Docker — substitute
> `docker compose` for `podman compose` in any command above.

### Development

#### Backend Development
- Navigate to `backend/` directory
- Run `dotnet restore` and `dotnet build`
- Use Visual Studio or VS Code for debugging

#### Frontend Development  
- Navigate to `frontend/` directory
- Run `npm install` to install dependencies
- Run `npm run dev` to start the development server
- The frontend will automatically proxy API calls to the backend

## Project Structure

```
.
├── frontend/       # Vite React frontend application
├── backend/        # .NET 10 Web API
├── docker/         # Docker configuration files  
├── docker-compose.yml  # Multi-container orchestration
└── README.md       # This file
```

## Features

- Full Docker containerization for local development
- PostgreSQL database persistence
- API endpoints with Swagger/OpenAPI documentation
- CORS configuration for frontend-backend communication
- Environment-specific configuration
- Clean separation of frontend and backend components

## API Endpoints

The backend API provides:
- `/api/weatherforecast` - Sample endpoint demonstrating API functionality
- All standard CRUD operations can be implemented via controllers

## Database Configuration

- Uses PostgreSQL 15
- Connection string configured in `appsettings.json`
- Entity Framework Core used for data access
- Migrations support included

## Next Steps

To extend this application:
1. Add more controllers to the backend API
2. Implement domain models and data access logic
3. Create frontend components that consume the API endpoints
4. Add authentication and authorization
5. Implement database migrations and seed data
6. Add more sophisticated testing

## Troubleshooting

If you encounter issues:
1. Ensure the Podman machine is running (`podman machine list`); on Linux,
   ensure the Podman socket/service is available
2. Check that all ports (3000, 8080, 5432) are available
3. Verify your .NET SDK and Node.js installations
4. Run `podman compose down -v && podman compose up --build` to rebuild and
   restart containers
5. If the frontend shows `Unexpected token '<' ... is not valid JSON`,
   the `/api` requests aren't reaching the backend — rebuild the frontend
   image so the Caddy reverse proxy config is picked up
6. On rootless Podman, if binding a port below 1024 fails, either use the
   mapped ports above (all are >1024) or adjust
   `net.ipv4.ip_unprivileged_port_start`

# lit-app

## Project Overview

This project is a modern web application built with a Vite frontend (TypeScript/JavaScript) and .NET 10 backend, utilizing PostgreSQL for data persistence. The application adopts a containerized development approach using Docker for consistent local environments.

## Tech Stack

- **Frontend**: Vite with TypeScript/JavaScript
- **Backend**: .NET 10 (C#)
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

## Development Setup

### Prerequisites

1. Docker Desktop
2. .NET 10 SDK
3. Node.js (for Vite frontend)
4. Visual Studio Code or your preferred IDE

### Environment Configuration

1. Clone the repository
2. Navigate to project root directory
3. Run `docker-compose up -d` to start database services
4. Configure connection strings in backend service
5. Install frontend dependencies with `npm install`

### Building and Running

#### Backend (C#/.NET 10)
```bash
cd backend
dotnet restore
dotnet build
dotnet run
```

#### Frontend (Vite)
```bash
cd frontend
npm install
npm run dev
```

#### Docker Environment
```bash
docker-compose up -d
```

### Testing

#### Backend Tests
```bash
cd backend
dotnet test
```

#### Frontend Tests
```bash
cd frontend
npm run test
```

## Deployment

### Local Development
The application uses Docker Compose for local development:
- `docker-compose up` - Start all services
- `docker-compose down` - Stop all services
- `docker-compose build` - Build updated images

### Production Deployment
Ensure the following environment variables are set:
- `ASPNETCORE_ENVIRONMENT`
- Database connection strings
- API endpoint configurations

## Working with Both Components

When working on this hybrid application:

1. Always ensure databases are running via Docker (`docker-compose up -d`)
2. For backend changes, restore and build the .NET project:
   ```bash
   cd backend
   dotnet restore && dotnet build
   ```
3. For frontend changes, use Vite's development server:
   ```bash
   cd frontend
   npm run dev
   ```
4. Both components communicate via HTTP requests, with CORS configured for local development
5. Use environment-specific configuration files for different deployment targets

## Troubleshooting

1. If database connections fail: 
   - Verify `docker-compose up -d` is running
   - Check connection strings in `appsettings.json`
2. If frontend fails to load:
   - Verify Node.js dependencies are installed
   - Ensure backend API is running and accessible

## Additional Resources

- [Vite Documentation](https://vitejs.dev/)
- [.NET 10 Documentation](https://learn.microsoft.com/en-us/dotnet/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/)
- [Docker Documentation](https://docs.docker.com/)
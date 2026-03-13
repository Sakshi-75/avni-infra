# Avni Infrastructure

Infrastructure setup for the Avni application using Docker Compose.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         Docker Host                              │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │                    avni-frontend                        │    │
│  │                  (Nginx + React App)                    │    │
│  │                    Port: 6010                           │    │
│  └──────────────────────┬──────────────────────────────────┘    │
│                         │                                        │
│                         │ HTTP Requests                          │
│                         ▼                                        │
│  ┌────────────────────────────────────────────────────────┐    │
│  │                    avni-backend                         │    │
│  │              (Spring Boot Application)                  │    │
│  │                    Port: 8021                           │    │
│  └──────────────────────┬──────────────────────────────────┘    │
│                         │                                        │
│                         │ JDBC Connection                        │
│                         ▼                                        │
│  ┌────────────────────────────────────────────────────────┐    │
│  │                      avni-db                            │    │
│  │                  (PostgreSQL 14)                        │    │
│  │                    Port: 5432                           │    │
│  │                                                         │    │
│  │  Volume: postgres_data (persistent storage)            │    │
│  │  Init: init-db.sql (schema setup)                      │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘

External Access:
  User Browser → http://localhost:6010 → Frontend
  API Calls → http://localhost:8021 → Backend
```

## Prerequisites

- Docker (version 20.10 or higher)
- Docker Compose (version 1.29 or higher)
- Git
- Minimum 4GB RAM available for containers
- Ports 5432, 6010, and 8021 must be available

## Deployment Steps

### 1. Clone the Repository

```bash
git clone https://github.com/Sakshi-75/avni-infra.git
cd avni-infra
```

### 2. Verify Prerequisites

Check Docker installation:
```bash
docker --version
docker-compose --version
```

Check port availability:
```bash
# On macOS/Linux
lsof -i :5432
lsof -i :6010
lsof -i :8021
```

### 3. Start the Application

```bash
docker-compose up -d
```

This will:
- Pull the required Docker images (PostgreSQL, backend, frontend)
- Create a Docker network for service communication
- Initialize the database with `init-db.sql`
- Start all services in the correct order

### 4. Verify Deployment

Check service status:
```bash
docker-compose ps
```

All services should show "Up" status.

Check logs:
```bash
docker-compose logs -f
```

### 5. Access the Application

- Frontend: http://localhost:6010
- Backend API: http://localhost:8021
- Database: localhost:5432 (internal use)

## Services

- **Database (PostgreSQL)**: Port 5432
- **Backend**: Port 8021
- **Frontend**: Port 6010

## Access

- Frontend: http://localhost:6010
- Backend API: http://localhost:8021

## Environment Variables

Database credentials are configured in `docker-compose.yml`:
- User: `openchs`
- Password: `password`
- Database: `openchs`

## Commands

### Start Services
```bash
docker-compose up -d
```

### Stop Services
```bash
docker-compose down
```

### Stop and Remove Volumes (Clean Reset)
```bash
docker-compose down -v
```

### View Logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f db
```

### Restart Services
```bash
# All services
docker-compose restart

# Specific service
docker-compose restart backend
```

### Check Service Status
```bash
docker-compose ps
```

### Update Images
```bash
docker-compose pull
docker-compose up -d
```

## Troubleshooting

### Services Not Starting
- Check if ports are already in use
- Verify Docker daemon is running
- Check logs: `docker-compose logs`

### Database Connection Issues
- Wait for database health check to pass
- Verify credentials in `docker-compose.yml`
- Check database logs: `docker-compose logs db`

### Frontend Not Loading
- Ensure backend is running: `docker-compose ps`
- Check frontend logs: `docker-compose logs frontend`
- Verify port 6010 is accessible

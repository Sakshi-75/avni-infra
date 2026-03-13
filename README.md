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

- Docker
- Docker Compose

## Quick Start

```bash
docker-compose up -d
```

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

Start services:
```bash
docker-compose up -d
```

Stop services:
```bash
docker-compose down
```

View logs:
```bash
docker-compose logs -f
```

Restart services:
```bash
docker-compose restart
```

# MedAir Docker Setup

## Prerequisites
- Docker Desktop installed and running
- At least 4GB of RAM available for Docker

## Quick Start

### 1. Build and start all services
```bash
docker-compose up -d
```

### 2. View logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f backend
docker-compose logs -f frontend
docker-compose logs -f mysql
```

### 3. Stop all services
```bash
docker-compose down
```

### 4. Stop and remove all data (including database)
```bash
docker-compose down -v
```

## Services

- **Frontend**: http://localhost (port 80)
- **Backend API**: http://localhost:8080
- **MySQL Database**: localhost:3306

## Environment Variables

Database credentials are configured in `docker-compose.yml`:
- Username: `root`
- Password: `12345`
- Database: `medair`

## Volumes

Data is persisted in Docker volumes:
- `mysql_data`: Database files
- `uploads`: File uploads from the application
- `logs`: Application logs

## Development

### Rebuild after code changes
```bash
# Rebuild specific service
docker-compose build backend
docker-compose up -d backend

# Rebuild all
docker-compose build
docker-compose up -d
```

### Access database
```bash
docker exec -it medair-mysql mysql -uroot -p12345 medair
```

### View backend logs
```bash
docker exec -it medair-backend tail -f /root/home/medair/logfile.log
```

## Troubleshooting

### Backend fails to connect to database
Wait a few seconds for MySQL to fully start. The backend will automatically retry.

### Port conflicts
If ports 80, 8080, or 3306 are already in use, modify the port mappings in `docker-compose.yml`:
```yaml
ports:
  - "8081:8080"  # Use port 8081 instead of 8080
```

### Clear everything and start fresh
```bash
docker-compose down -v
docker system prune -a
docker-compose up -d
```

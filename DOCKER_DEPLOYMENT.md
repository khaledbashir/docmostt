# Docmost Docker Deployment Guide

## Prerequisites
- Docker and Docker Compose installed on your VPS

## Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/docmost.git
   cd docmost
   ```

2. **Start the services:**
   ```bash
   docker compose up -d
   ```

3. **Run database migrations:**
   ```bash
   docker compose exec server pnpm run migration:latest
   ```

4. **Access the application:**
   - Open http://your-vps-ip:3000 in your browser
   - Default login: admin@example.com / password

## Services
- **Frontend & Backend**: Port 3000
- **PostgreSQL Database**: Port 5432 (internal only)
- **Redis**: Port 6379 (internal only)

## Environment Variables
The `.env` file is already configured for Docker services:
- Database: `postgresql://docmost:password@db:5432/docmost?schema=public`
- Redis: `redis://redis:6379`

## Volumes
- `db_data`: PostgreSQL data persistence
- `redis_data`: Redis data persistence
- `docmost`: Application data (for file uploads)

## Useful Commands
```bash
# View logs
docker compose logs -f

# Stop services
docker compose down

# Rebuild and restart
docker compose up -d --build

# Run migrations
docker compose exec server pnpm run migration:latest
```
# Production Environment - Expense Tracker API

This is the **production/live** environment for the Expense Tracker application. It runs on **standard ports** (443 HTTPS, 5432 PostgreSQL).

**Location**: `/app/expense-tracker`

---

## Table of Contents

1. [Quick Start](#quick-start)
2. [Environment Details](#environment-details)
3. [Deployment](#deployment)
4. [Monitoring & Maintenance](#monitoring--maintenance)
5. [Backup & Recovery](#backup--recovery)
6. [Security](#security)
7. [Troubleshooting](#troubleshooting)

---

## Quick Start

### Prerequisites

- Docker & Docker Compose
- Valid SSL certificates (or self-signed for testing)
- `.env` file with production secrets

### Start Production Environment

```bash
# Navigate to production directory
cd /app/expense-tracker

# Create environment file
cp .env.example .env

# ⚠️ IMPORTANT: Edit with REAL production secrets
nano .env

# Verify .env exists and contains real values
cat .env

# Start all containers
docker compose up -d

# Verify it's running
curl -k https://localhost/health

# View logs
docker compose logs -f api
```

### Access Production API

| Resource | URL |
|----------|-----|
| API Base URL | `https://localhost/api` |
| Health Check | `https://localhost/health` |
| PostgreSQL | `localhost:5432` |

---

## Environment Details

### Port Configuration

**Standard Production Ports**:

```
Production Environment (STANDARD):
┌──────────────────────┐
│ nginx: 443 (HTTPS)   │
│ http: 8080 (redirect)│
│ db: 5432             │
└──────────────────────┘

Development Environment (DIFFERENT):
┌──────────────────────┐
│ nginx: 8443 (HTTPS)  │
│ http: 8081           │
│ db: 5433             │
└──────────────────────┘

Both can run simultaneously on same server!
```

### Docker Compose Services

```yaml
services:
  db:
    image: postgres:15-alpine
    restart: always
    ports:
      - "5432:5432"
    env_file:
      - .env
    volumes:
      - ./tracker-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U expense_admin -d expenses_db"]
      interval: 5s
      timeout: 5s
      retries: 5
  
  api:
    image: ghcr.io/raswanth-u/expense-tracker-api:latest
    restart: always
    depends_on:
      db:
        condition: service_healthy
    env_file:
      - .env
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
  
  nginx:
    image: nginx:alpine
    restart: always
    ports:
      - "8080:80"
      - "443:443"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro
    depends_on:
      - api
```

### Network Architecture

```
┌─────────────────────────────────────────────────────┐
│  DOCKER NETWORK: expense-tracker_default            │
│  Subnet: 172.19.0.0/16                              │
│                                                      │
│  Container-to-Container (via service names):        │
│  ┌──────────┐     ┌──────┐     ┌─────────┐         │
│  │  nginx   │ ──> │ api  │ ──> │   db    │         │
│  │172.19.0.4│     │172.19│     │172.19.0.2         │
│  └──────────┘     └─0.3──┘     └─────────┘         │
│  :443                                               │
│  (external)                                         │
│                                                      │
│  Nginx routing:                                      │
│  Client :443 -> nginx:443 -> upstream api:8000      │
└─────────────────────────────────────────────────────┘
```

---

## Deployment

### From Docker Hub

The production environment uses pre-built images from GitHub Container Registry:

```bash
# .env file contains image reference
docker compose pull

# Start with latest image
docker compose up -d

# View what's running
docker compose ps
```

### CI/CD Pipeline

Automated deployment via `.github/workflows/cd.yml`:

```
1. Code pushed to main branch
2. CI tests run (pytest)
3. Docker image built & pushed to ghcr.io
4. GitHub Actions SSH into production server
5. SSH pulls latest image via Tailscale
6. Services restarted with new version
7. Health check verifies deployment
```

### Manual Updates

```bash
# Pull latest image
docker compose pull

# Stop old containers
docker compose down

# Start new version
docker compose up -d

# Verify health
curl -k https://localhost/health

# Check logs for errors
docker compose logs api | tail -50
```

---

## Monitoring & Maintenance

### Health Checks

```bash
# Basic health check
curl -k https://localhost/health

# Check all containers are running
docker compose ps

# Verify database is healthy
docker compose exec db pg_isready -U expense_admin

# Check API is responding internally
docker compose exec api curl http://localhost:8000/health

# Monitor logs
docker compose logs -f api
```

### Performance Monitoring

```bash
# View container resource usage
docker stats

# Specific container
docker compose stats api

# View historical logs for patterns
docker compose logs api | grep "ERROR\|WARN" | tail -20
```

### Restart Services (if needed)

```bash
# Graceful restart
docker compose restart api

# Or full restart
docker compose down
docker compose up -d

# Always verify health after restart
curl -k https://localhost/health
```

---

## Backup & Recovery

### Database Backups

```bash
# Manual backup
docker compose exec db pg_dump -U expense_admin expenses_db > backup_prod_$(date +%Y%m%d_%H%M%S).sql

# Compressed backup (recommended for large DBs)
docker compose exec db pg_dump -U expense_admin -Fc expenses_db > backup_prod_$(date +%Y%m%d_%H%M%S).dump

# Scheduled backup (cron)
# Add to /etc/cron.d/expense-backup:
# 0 2 * * * cd /app/expense-tracker && docker compose exec -T db pg_dump -U expense_admin expenses_db > /backup/prod_$(date +\%Y\%m\%d).sql
```

### Restore from Backup

```bash
# Stop API first to prevent concurrent access
docker compose stop api

# Restore from SQL backup
docker compose exec -T db psql -U expense_admin expenses_db < backup_prod_20260102.sql

# Or from compressed backup
docker compose exec -T db pg_restore -U expense_admin -d expenses_db backup_prod_20260102.dump

# Start API again
docker compose start api

# Verify health
curl -k https://localhost/health
```

### Verify Backup Integrity

```bash
# Check backup file size
ls -lh backup_prod_*.sql

# Test restore to temporary database
docker compose exec db psql -U expense_admin -c "CREATE DATABASE test_restore;"
docker compose exec -T db psql -U expense_admin test_restore < backup_prod_latest.sql

# Drop test database
docker compose exec db psql -U expense_admin -c "DROP DATABASE test_restore;"

# Cleanup backup files (keep last 30 days)
find /app/expense-tracker -name "backup_prod_*.sql" -mtime +30 -delete
```

---

## Security

### Environment Secrets

**CRITICAL**: Secrets in `.env` file, NOT in code or config!

```bash
# ✅ GOOD: Production secrets in .env
.env
API_KEY=prod-key-production-grade
POSTGRES_PASSWORD=strong_production_password_123
DATABASE_URL=postgresql://expense_admin:strong_production_password_123@db:5432/expenses_db

# ❌ BAD: Hardcoded secrets
docker-compose.yaml
API_KEY: prod-key-123  # EXPOSED IN GIT!
```

### Secrets Setup

```bash
# 1. Create .env with real production values
cp .env.example .env

# 2. Generate strong passwords
openssl rand -base64 32

# 3. Set restrictive permissions
chmod 600 .env

# 4. Verify it's in .gitignore
grep ".env" .gitignore

# 5. Never commit .env file
git status | grep ".env"  # Should show nothing
```

### SSL Certificates

```bash
# For production: Use valid certificates from Let's Encrypt/CA
# NOT self-signed certificates!

# Check certificate validity
openssl x509 -in nginx/ssl/cert.pem -text -noout

# Check expiration date
openssl x509 -in nginx/ssl/cert.pem -noout -dates

# Set expiration reminder (cron job)
# 0 0 * * * certbot renew --quiet
```

### Network Security

```bash
# Only expose necessary ports
# 443 (HTTPS) - YES
# 8080 (HTTP) - YES (only for redirect to HTTPS)
# 5432 (DB) - NO (use Unix socket or localhost only)

# Nginx should reject direct DB connections:
# Database is NOT accessible from outside via port 5432
# It's only accessible to containers in the same network
```

---

## Troubleshooting

### API Won't Start

```bash
# Check logs
docker compose logs api

# Common issues:
# 1. Database not healthy yet
docker compose logs db

# 2. Port 8080 or 443 already in use
lsof -i :443
lsof -i :8080

# 3. .env file missing or invalid
cat .env | head -10

# 4. Image pull failed
docker compose pull api
```

### Database Connection Errors

```bash
# Check database is running and healthy
docker compose ps db

# Verify database is accepting connections
docker compose exec db pg_isready -U expense_admin

# Check DATABASE_URL in .env
grep DATABASE_URL .env

# Check logs
docker compose logs db
```

### Nginx 502 Bad Gateway

```bash
# 1. Check API container is running
docker compose ps api

# 2. Check API responds internally
docker compose exec api curl http://localhost:8000/health

# 3. Test nginx configuration
docker compose exec nginx nginx -t

# 4. Check nginx logs
docker compose logs nginx

# 5. Restart nginx
docker compose restart nginx
```

### High CPU/Memory Usage

```bash
# Check which container is using resources
docker stats

# Check for connection leaks
docker compose exec db psql -U expense_admin -c "SELECT count(*) FROM pg_stat_activity;"

# Check for slow queries
docker compose exec db psql -U expense_admin -d expenses_db -c "
SELECT query, mean_time, calls 
FROM pg_stat_statements 
ORDER BY mean_time DESC LIMIT 10;
"

# Restart services to clear memory
docker compose restart
```

---

## Best Practices

### Do's ✅

- **Monitor regularly**: Check health endpoint daily
- **Backup frequently**: Daily encrypted backups
- **Update promptly**: Pull latest images regularly
- **Use valid certs**: Never self-signed in production
- **Log rotation**: Docker json-file driver limits logs
- **Resource limits**: Set memory/CPU limits
- **Alerts**: Monitor health checks and set alerts
- **Documentation**: Keep runbooks updated

### Don'ts ❌

- **Don't disable SSL**: Always use HTTPS
- **Don't expose database**: Port 5432 internal only
- **Don't commit secrets**: .env must be in .gitignore
- **Don't mix dev/prod**: Separate credentials
- **Don't ignore errors**: Check logs immediately
- **Don't skip backups**: Daily backups mandatory
- **Don't use self-signed certs**: Only for testing
- **Don't forget health checks**: Monitor actively

---

## Disaster Recovery

### Total Data Loss Scenario

```bash
# 1. Stop all services
docker compose down

# 2. Remove corrupted data volume
docker volume ls | grep expense-tracker
docker volume rm expense-tracker_tracker-data

# 3. Restart services (creates fresh DB)
docker compose up -d

# 4. Restore from backup
docker compose exec -T db psql -U expense_admin expenses_db < latest_backup.sql

# 5. Verify data
docker compose exec db psql -U expense_admin expenses_db -c "SELECT count(*) FROM users;"

# 6. Monitor for issues
docker compose logs -f api
```

### Container Crash Loop

```bash
# 1. Check logs for errors
docker compose logs api

# 2. Temporary fix: Stop crashing service
docker compose stop api

# 3. Investigate logs
docker compose logs api | tail -100

# 4. Fix underlying issue (usually .env or DB)

# 5. Restart
docker compose start api

# 6. Verify health
curl -k https://localhost/health
```

---

## Performance Optimization

### Database Optimization

```bash
# Run VACUUM ANALYZE (maintenance)
docker compose exec db psql -U expense_admin -d expenses_db -c "VACUUM ANALYZE;"

# Create indexes on frequently queried columns
docker compose exec db psql -U expense_admin -d expenses_db -c "
CREATE INDEX idx_expenses_user_date 
ON expenses(user_id, created_at);
"

# Check query performance
docker compose exec db psql -U expense_admin -d expenses_db -c "
EXPLAIN ANALYZE SELECT * FROM expenses WHERE user_id = 1 LIMIT 10;
"
```

### Container Resource Optimization

In `docker-compose.yaml`:

```yaml
api:
  deploy:
    resources:
      limits:
        cpus: '1.0'
        memory: 1G
      reservations:
        cpus: '0.5'
        memory: 512M

db:
  deploy:
    resources:
      limits:
        cpus: '2.0'
        memory: 2G
      reservations:
        cpus: '1.0'
        memory: 1G
```

---

## Support & References

- **GitHub Repository**: https://github.com/raswanth-u/expense-tracker-api
- **CI/CD Workflow**: See `.github/workflows/cd.yml`
- **API Documentation**: `https://localhost/api/docs` (when running)
- **CLI Documentation**: [See CLI README](../expense-tracker-app/expense-cli/README.md)

---

**Location**: `/app/expense-tracker`  
**Port**: 443 (HTTPS standard)  
**Database**: localhost:5432  
**Last Updated**: January 2026

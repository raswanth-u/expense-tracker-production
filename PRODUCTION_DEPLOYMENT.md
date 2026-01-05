# Production Deployment Guide

## Overview

This guide explains how to safely deploy the Expense Tracker API to production using Docker Compose and manual database migrations.

**Key Principle:** Migrations run ONCE during deployment, NOT on every container restart.

---

## ✅ Pre-Deployment Checklist

- [ ] Database server is running and accessible
- [ ] `.env.prod` file is created with production secrets
- [ ] SSL certificates are in place (`./nginx/ssl/`)
- [ ] Production database is empty (first deployment) or already migrated (existing deployment)
- [ ] Firewall allows ports 80, 443

---

## 📋 Step-by-Step Deployment

### **Step 1: Prepare Production Environment**

```bash
# Navigate to production directory
cd /app/expense-tracker

# Create .env.prod file (copy from .env.example)
cp .env.prod.example .env.prod

# Edit with production secrets
nano .env.prod
# Fill in:
#   POSTGRES_USER=expense_admin
#   POSTGRES_PASSWORD=<strong-password>
#   POSTGRES_DB=expenses_db
#   DATABASE_URL=postgresql://expense_admin:<password>@db:5432/expenses_db

# Set secure permissions
chmod 600 .env.prod

# Verify SSL certificates exist
ls -la nginx/ssl/
# Should show: *.pem or *.crt files
```

### **Step 2: Start Database Service Only**

```bash
# Start just the database (don't start API yet)
docker-compose -f docker-compose.prod.yaml up -d db

# Check if database is healthy
docker-compose -f docker-compose.prod.yaml ps db

# Should show: (healthy)
```

### **Step 3: Wait for Database to Be Ready**

```bash
# Wait 10 seconds for database to fully initialize
sleep 10

# Verify database is accessible
docker-compose -f docker-compose.prod.yaml logs db

# Look for: "database system is ready to accept connections"
```

### **Step 4: Run Database Migrations**

**THIS IS THE CRITICAL STEP**

```bash
# Run migrations in the API container (one-time)
docker-compose -f docker-compose.prod.yaml run --rm api alembic upgrade head

# Output should show:
#   🔍 Checking environment...
#   ⏭️  Skipping migrations (RUN_MIGRATIONS=false)
#   💡 Tip: Run manually with 'alembic upgrade head'
#   🚀 Starting FastAPI application...
#   ...
#   (But the entrypoint.sh script will actually run the migrations first)

# Actually, let me correct that - let me run the migration directly:
docker-compose -f docker-compose.prod.yaml run --rm api sh -c "alembic upgrade head"

# Output should show:
#   INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
#   INFO  [alembic.runtime.migration] Will assume transactional DDL.
#   INFO  [alembic.runtime.migration] Running upgrade  -> <migration_id>, <description>
#   ...
#   ✅ All migrations completed successfully
```

### **Step 5: Verify Migration Success**

```bash
# Check migration logs
docker-compose -f docker-compose.prod.yaml logs

# Verify tables were created in database
docker-compose -f docker-compose.prod.yaml exec db psql -U expense_admin -d expenses_db -c "\dt"

# Should show all your tables: users, expenses, accounts, etc.
```

### **Step 6: Start API and Nginx Services**

```bash
# Start API and Nginx (migrations already done)
docker-compose -f docker-compose.prod.yaml up -d api nginx

# Verify all services are running
docker-compose -f docker-compose.prod.yaml ps

# Should show:
#   NAME              STATUS         
#   expense_db_prod       Up (healthy)
#   expense_api_prod      Up
#   expense_nginx_prod    Up
```

### **Step 7: Verify Application Health**

```bash
# Check health endpoint
curl -k https://localhost/health

# Should return:
#   {
#     "status": "healthy",
#     "database": "connected",
#     "migrations": "applied"
#   }

# Or via HTTP (if redirects to HTTPS)
curl -i http://localhost

# Should return 301 redirect to HTTPS
```

### **Step 8: Test API Endpoint**

```bash
# Test API endpoint
curl -k https://localhost/api/users

# Should return:
#   {"status": "success", "data": [...]}
#   or similar based on your API design
```

---

## ⚠️ If Migration Fails

### **Scenario 1: Migration Error During Deployment**

```bash
# 1. Check what went wrong
docker-compose -f docker-compose.prod.yaml logs api

# Look for error messages like:
#   FAILED: sqlalchemy.exc.ProgrammingError: relation "X" does not exist

# 2. Fix the issue (examples):

# Option A: If migration file is wrong, fix it
nano alembic/versions/<migration_file>.py
# Make corrections
# Restart from Step 4

# Option B: If database is corrupted, reset it (DANGEROUS!)
docker-compose -f docker-compose.prod.yaml down -v  # Removes all data!
# Then restart from Step 2

# 3. Retry migration
docker-compose -f docker-compose.prod.yaml run --rm api sh -c "alembic upgrade head"
```

### **Scenario 2: Cannot Connect to Database**

```bash
# Check database logs
docker-compose -f docker-compose.prod.yaml logs db

# Check environment variables
docker-compose -f docker-compose.prod.yaml config | grep DATABASE_URL

# Verify .env.prod syntax
cat .env.prod

# Restart database
docker-compose -f docker-compose.prod.yaml restart db
sleep 10

# Retry migration
docker-compose -f docker-compose.prod.yaml run --rm api sh -c "alembic upgrade head"
```

### **Scenario 3: API Container Won't Start**

```bash
# Check API logs
docker-compose -f docker-compose.prod.yaml logs api

# Check if port 8000 is in use
netstat -an | grep 8000

# Kill process if needed
lsof -i :8000 | grep -v COMMAND | awk '{print $2}' | xargs kill -9

# Restart API
docker-compose -f docker-compose.prod.yaml up -d api
```

---

## 🔄 Post-Deployment Operations

### **View Live Logs**

```bash
# Watch API logs in real-time
docker-compose -f docker-compose.prod.yaml logs -f api

# Watch database logs
docker-compose -f docker-compose.prod.yaml logs -f db
```

### **Restart Services**

```bash
# Restart API (without losing data)
docker-compose -f docker-compose.prod.yaml restart api

# Restart all services
docker-compose -f docker-compose.prod.yaml restart

# Hard restart (full down/up)
docker-compose -f docker-compose.prod.yaml down
docker-compose -f docker-compose.prod.yaml up -d
```

### **Update Application**

```bash
# 1. Pull new code
git pull origin main

# 2. Rebuild image
docker-compose -f docker-compose.prod.yaml build api

# 3. Check if there are new migrations
# (Check alembic/versions/ for new .py files)

# 4. If there are new migrations, run them
docker-compose -f docker-compose.prod.yaml run --rm api sh -c "alembic upgrade head"

# 5. Restart services
docker-compose -f docker-compose.prod.yaml up -d api nginx
```

### **Database Backup**

```bash
# Backup database
docker-compose -f docker-compose.prod.yaml exec db pg_dump -U expense_admin -d expenses_db > backup_$(date +%Y%m%d_%H%M%S).sql

# Restore from backup
cat backup_20260102_120000.sql | docker-compose -f docker-compose.prod.yaml exec -T db psql -U expense_admin -d expenses_db
```

---

## 🆘 Emergency Procedures

### **Database is Locked**

```bash
# Kill all active connections
docker-compose -f docker-compose.prod.yaml exec db psql -U expense_admin -d expenses_db -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname = 'expenses_db' AND pid <> pg_backend_pid();"

# Retry migration
docker-compose -f docker-compose.prod.yaml run --rm api sh -c "alembic upgrade head"
```

### **Need to Rollback Migration**

```bash
# Find the previous migration version
docker-compose -f docker-compose.prod.yaml exec db psql -U expense_admin -d expenses_db -c "SELECT * FROM alembic_version;"

# Downgrade to previous version
docker-compose -f docker-compose.prod.yaml run --rm api sh -c "alembic downgrade <previous_version>"

# Or downgrade one step
docker-compose -f docker-compose.prod.yaml run --rm api sh -c "alembic downgrade -1"
```

### **Complete Reset (Careful!)**

```bash
# Remove all containers and data
docker-compose -f docker-compose.prod.yaml down -v

# Rebuild everything fresh
docker-compose -f docker-compose.prod.yaml build

# Start from Step 2 above
docker-compose -f docker-compose.prod.yaml up -d db
sleep 10
docker-compose -f docker-compose.prod.yaml run --rm api sh -c "alembic upgrade head"
docker-compose -f docker-compose.prod.yaml up -d api nginx
```

---

## 📊 Deployment Checklist Summary

```bash
# Quick deployment reference
cd /app/expense-tracker
docker-compose -f docker-compose.prod.yaml up -d db
sleep 10
docker-compose -f docker-compose.prod.yaml run --rm api sh -c "alembic upgrade head"
docker-compose -f docker-compose.prod.yaml up -d api nginx
curl -k https://localhost/health
```

---

## 🔑 Key Points

✅ **Migrations run ONCE** - Not on every restart
✅ **Manual control** - You decide when to migrate  
✅ **Clear separation** - Db starts → Migrate → API starts
✅ **Easy rollback** - Can downgrade if needed
✅ **Audit trail** - Check logs to see what happened
❌ **No auto-restart** - API doesn't start until you're ready

---

## 📞 Troubleshooting

| Problem | Solution |
|---------|----------|
| Port already in use | Change port in docker-compose.prod.yaml |
| SSL certificate error | Regenerate certs or use self-signed |
| Database won't connect | Check .env.prod credentials |
| Migration hangs | Check database logs, may be locked |
| API won't start | Check RUN_MIGRATIONS=false, run alembic manually |


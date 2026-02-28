# SOP: Deploy Hive Core Infrastructure

> **SOP ID**: SOP-001  
> **Created**: 2026-02-27  
> **Purpose**: Deploy Qdrant + Redis + nginx via docker-compose

---

## 1. Overview

This SOP covers deploying the core infrastructure services for the Home Butler Chat memory system.

## 2. Prerequisites

- Docker installed
- Docker Compose installed
- Access to `/home/nosrcadmin/aos/_HIVE/operations/config/`

## 3. Steps

### 3.1 Navigate to config directory

```bash
cd /home/nosrcadmin/aos/_HIVE/operations/config/
```

### 3.2 Review configuration

```bash
# Check docker-compose.yml
cat docker-compose.yml

# Check nginx.conf  
cat nginx.conf
```

### 3.3 Deploy services

```bash
# Start all services
docker-compose up -d

# Verify services are running
docker-compose ps
```

### 3.4 Verify health

```bash
# Check Qdrant
curl http://localhost:6333/health

# Check Redis
docker exec hive-redis redis-cli ping

# Check nginx
curl http://localhost/health
```

### 3.5 View logs

```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f qdrant
docker-compose logs -f redis
docker-compose logs -f nginx
```

### 3.6 Stop services

```bash
docker-compose down
```

## 4. Expected Output

### Health Checks

```bash
# Qdrant should return:
{"status":"ok","version":"1.x.x"}

# Redis should return:
PONG

# Nginx should return:
healthy
```

## 5. Troubleshooting

### Qdrant won't start

```bash
# Check logs
docker-compose logs qdrant

# Common issue: port already in use
# Check: netstat -tlnp | grep 6333
```

### Redis won't start

```bash
# Check logs
docker-compose logs redis

# Common issue: volume permissions
# Fix: sudo chown -R 1000:1000 ./redis_data
```

## 6. Configuration Notes

- Qdrant API: http://localhost:6333
- Qdrant gRPC: localhost:6334
- Redis: localhost:6379
- nginx: http://localhost:80

## 7. Related Documents

- `system-context-awareness.md` - System design
- `AGENTS.md` - Operational memory
- `docker-compose.yml` - Service definition
- `nginx.conf` - Server configuration

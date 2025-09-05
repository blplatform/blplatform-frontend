# Frappe LMS Docker Development Setup Guide

> **🎯 Senior Engineer's Guide**: Complete local development environment setup for Frappe LMS using Docker

## Prerequisites

### System Requirements
- **Docker**: v20.10+ 
- **Docker Compose**: v2.0+
- **RAM**: 4GB+ available (8GB+ recommended)
- **Ports**: 8000, 8080, 9000 must be available

### Verify Prerequisites
```bash
docker --version          # Should show v20.10+
docker compose version    # Should show v2.0+
docker info | grep Memory # Check available memory
```

## Quick Start (5-minute setup)

### Option A: Basic Docker Setup
```bash
# 1. Clone and navigate to docker directory
cd docker

# 2. Start the stack (MariaDB + Redis + Frappe)
docker compose up -d

# 3. Check logs for completion (takes ~5 minutes)
docker compose logs -f frappe

# 4. Access the application
# URL: http://lms.localhost:8000/lms
# Username: Administrator  
# Password: admin
```

### Option B: Full Development Setup (Recommended)
```bash
# 1. Start backend in Docker
cd docker && docker compose up -d

# 2. Wait for initialization to complete
docker compose logs -f frappe | grep "bench start"

# 3. In new terminal, start frontend dev server  
cd ../frontend && yarn install && yarn dev

# 4. Access development frontend
# URL: http://localhost:8080/lms
# Backend API: http://lms.localhost:8000
```

## Architecture Overview

### Stack Components
```
┌─────────────────────────────────────────┐
│  Frontend (Vue 3 + Vite)               │
│  Port: 8080 (dev) / 9000 (production)  │
└─────────────────┬───────────────────────┘
                  │ API Calls
┌─────────────────▼───────────────────────┐
│  Frappe Framework (Python)             │
│  Port: 8000                             │
└─────────────────┬───────────────────────┘
                  │
    ┌─────────────▼──────┐    ┌──────────┐
    │  MariaDB 10.8      │    │  Redis   │
    │  Port: 3306        │    │  Cache   │
    └────────────────────┘    └──────────┘
```

### Container Details
- **frappe**: Main application server (frappe/bench:latest)
- **mariadb**: Database with UTF8MB4 charset
- **redis**: Caching and session storage

## Development Workflows

### Backend Development (Python/Frappe)

#### Making Backend Changes
```bash
# 1. Access the container
docker compose exec frappe bash

# 2. Navigate to app directory  
cd frappe-bench/apps/lms

# 3. Edit Python files (mounted from host)
# Files in lms/lms/ are automatically reflected

# 4. Clear cache after changes
bench --site lms.localhost clear-cache

# 5. Restart if needed
bench restart
```

#### Database Operations
```bash
# Access MariaDB
docker compose exec mariadb mysql -u root -p123 lms_localhost

# Run migrations
docker compose exec frappe bench --site lms.localhost migrate

# Install/update app
docker compose exec frappe bench --site lms.localhost install-app lms
```

### Frontend Development (Vue 3)

#### Development Server Setup
```bash
cd frontend

# Install dependencies
yarn install

# Start dev server with hot-reload
yarn dev

# Build for production
yarn build
```

#### Frontend Configuration
The Vite config (`frontend/vite.config.js`) includes:
- **Frappe UI plugin**: Integrates with backend
- **Proxy configuration**: Handles API calls to Docker backend
- **Hot Module Replacement**: Instant updates during development

#### API Integration
```javascript
// Frontend communicates with backend via:
// - Frappe UI resource system
// - Direct API calls to http://lms.localhost:8000
// - WebSocket connections for real-time updates
```

### Full-Stack Development

#### Recommended Workflow
```bash
# Terminal 1: Backend services
cd docker && docker compose up

# Terminal 2: Frontend development
cd frontend && yarn dev

# Terminal 3: Watch logs
docker compose logs -f frappe

# Terminal 4: Development commands
docker compose exec frappe bash
```

## Troubleshooting

### Common Issues & Solutions

#### 1. Setup Wizard Failures
```bash
# Symptom: AttributeError during user creation
# Solution: Reset the site
docker compose exec frappe bench --site lms.localhost reinstall --yes
```

#### 2. Asset Loading (404 Errors)
```bash
# Symptom: CSS/JS files not loading
# Solution: Rebuild frontend assets
cd frontend && yarn build

# Or set correct permissions
docker compose exec frappe bench --site lms.localhost set-config developer_mode 1
```

#### 3. Frontend CSRF Errors
```bash
# Add to site_config.json in container
docker compose exec frappe bash -c 'echo "{\"ignore_csrf\": 1}" > frappe-bench/sites/lms.localhost/site_config.json'

# Restart Frappe
docker compose restart frappe
```

#### 4. Port Conflicts
```bash
# Check what's using ports
lsof -i :8000 -i :8080 -i :9000

# Kill conflicting processes
kill -9 <PID>
```

#### 5. Database Connection Issues
```bash
# Reset MariaDB data
docker compose down -v
docker compose up -d

# Check database connectivity
docker compose exec frappe bench --site lms.localhost mariadb
```

### Performance Issues

#### Slow Container Startup
```bash
# Solution 1: Increase Docker resources (4GB+ RAM)
# Solution 2: Use volume delegation on macOS
volumes:
  - .:/workspace:delegated
```

#### Slow Frontend Hot-Reload  
```bash
# Solution: Use polling in vite.config.js
server: {
  watch: {
    usePolling: true
  }
}
```

## Advanced Configuration

### Custom Domain Setup
```bash
# 1. Add to /etc/hosts
echo "127.0.0.1 my-lms.local" >> /etc/hosts

# 2. Update site config
docker compose exec frappe bench --site lms.localhost set-config host_name "my-lms.local:8000"

# 3. Access via http://my-lms.local:8000/lms
```

### SSL Development Setup
```bash
# 1. Generate certificates (in docker/ directory)
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes

# 2. Update docker-compose.yml
volumes:
  - ./cert.pem:/home/frappe/cert.pem
  - ./key.pem:/home/frappe/key.pem

# 3. Configure Frappe for SSL
docker compose exec frappe bench --site lms.localhost set-config use_ssl 1
```

### Production Deployment
```bash
# 1. Build frontend for production
cd frontend && yarn build

# 2. Create production compose file
cp docker-compose.yml docker-compose.prod.yml

# 3. Update for production settings
# - Remove port 9000 exposure
# - Add nginx reverse proxy
# - Use production database credentials
# - Set appropriate resource limits
```

## Development Best Practices

### Code Organization
```bash
# Backend changes
lms/lms/              # Core Python modules
├── api.py            # API endpoints
├── utils.py          # Business logic
└── doctype/          # Data models

# Frontend changes  
frontend/src/
├── pages/            # Vue pages
├── components/       # Reusable components
└── stores/           # Pinia state management
```

### Git Workflow
```bash
# Always test in Docker environment before committing
cd docker && docker compose up -d
cd ../frontend && yarn dev

# Run tests
yarn test-local  # Cypress e2e tests

# Check code quality
pre-commit run --all-files
```

### Debugging

#### Backend Debugging
```bash
# Add to Python code
import frappe
frappe.log_error(message="Debug info", title="Debug")

# View error logs
docker compose exec frappe bench --site lms.localhost show-error-log
```

#### Frontend Debugging
```bash
# Vue DevTools available in browser
# Console logs visible in browser dev tools
# Network requests show API communication
```

## Performance Monitoring

### Resource Usage
```bash
# Monitor container resources
docker stats

# Check disk usage
docker system df

# View container logs
docker compose logs -f --tail=100 frappe
```

### Database Performance
```bash
# Check slow queries
docker compose exec mariadb mysqldumpslow /var/log/mysql/mariadb-slow.log

# Monitor connections
docker compose exec mariadb mysql -u root -p123 -e "SHOW PROCESSLIST;"
```

## Backup and Recovery

### Database Backup
```bash
# Backup site
docker compose exec frappe bench --site lms.localhost backup --with-files

# Restore from backup
docker compose exec frappe bench --site lms.localhost restore /path/to/backup
```

### Volume Management
```bash
# Backup volumes
docker run --rm -v lms_mariadb-data:/data -v $(pwd):/backup alpine tar czf /backup/mariadb-backup.tar.gz -C /data .

# Restore volumes
docker run --rm -v lms_mariadb-data:/data -v $(pwd):/backup alpine tar xzf /backup/mariadb-backup.tar.gz -C /data
```

---

## Quick Reference Commands

```bash
# Start/Stop
docker compose up -d               # Start all services
docker compose down                # Stop all services  
docker compose down -v             # Stop and remove volumes

# Logs
docker compose logs -f frappe      # Follow Frappe logs
docker compose logs -f --tail=50   # Last 50 lines from all services

# Container Access
docker compose exec frappe bash    # Access Frappe container
docker compose exec mariadb mysql -u root -p123  # Access database

# Frappe Commands (inside container)
bench --site lms.localhost clear-cache      # Clear cache
bench --site lms.localhost migrate          # Run migrations
bench --site lms.localhost backup           # Backup site
bench restart                               # Restart services
```

**🚀 You're now ready for Frappe LMS development!** Start with the Quick Start section and refer back to specific workflows as needed.
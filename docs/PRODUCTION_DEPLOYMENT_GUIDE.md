# 🚀 Frappe LMS Production Deployment Guide
> **DevOps Engineer's Complete Guide**: Deploy your LMS to production with frontend on Vercel, backend on VPS, and managed database

## 📋 Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Prerequisites & Cost Estimation](#prerequisites--cost-estimation)
3. [Database Setup (Managed)](#database-setup-managed)
4. [Backend Deployment (VPS/Hostinger)](#backend-deployment-vpshostinger)
5. [Frontend Deployment (Vercel)](#frontend-deployment-vercel)
6. [Domain & SSL Configuration](#domain--ssl-configuration)
7. [Monitoring & Maintenance](#monitoring--maintenance)
8. [Troubleshooting](#troubleshooting)

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    PRODUCTION ARCHITECTURE              │
└─────────────────────────────────────────────────────────┘

Internet Users
      │
      ▼
┌─────────────────┐    CDN/Edge     ┌──────────────────┐
│   Your Domain   │◄──────────────► │   Vercel CDN     │
│  yourlms.com    │                 │  (Frontend)      │
└─────────────────┘                 └──────────────────┘
      │                                      │
      │ API Calls                           │
      ▼                                      │
┌─────────────────┐                         │
│  VPS/Hostinger  │◄────────────────────────┘
│  (Backend API)  │
│  - Frappe       │         ┌──────────────────┐
│  - Nginx        │────────►│  Managed MySQL   │
│  - Redis        │         │  (PlanetScale/   │
└─────────────────┘         │   Railway/AWS)   │
                            └──────────────────┘
```

## 💰 Prerequisites & Cost Estimation

### Required Accounts & Services
- **Domain Registrar**: Namecheap/GoDaddy ($10-15/year)
- **Frontend**: Vercel (Free tier available)
- **Backend**: VPS provider (Hostinger/DigitalOcean/Linode)
- **Database**: Managed MySQL service
- **DNS**: Cloudflare (Free tier)

### Monthly Cost Breakdown
```
🔸 Domain: $1-2/month
🔸 Frontend (Vercel): $0 (Free tier)
🔸 Backend VPS: $5-20/month
🔸 Database: $5-15/month
🔸 Total: ~$11-37/month
```

### Technical Requirements
- Basic command line knowledge
- SSH client (Terminal on Mac/Linux, PuTTY on Windows)
- Git installed locally
- Your domain name ready

## 🗄️ Database Setup (Managed)

### Option A: PlanetScale (Recommended for beginners)

**Step 1: Create PlanetScale Account**
```bash
# 1. Go to https://planetscale.com
# 2. Sign up with GitHub
# 3. Create new database: "frappe-lms"
# 4. Select region closest to your users
```

**Step 2: Get Connection Details**
```bash
# In PlanetScale dashboard:
# 1. Go to your database
# 2. Click "Connect"
# 3. Select "General" format
# 4. Copy connection details
```

**Step 3: Save Connection String**
```bash
# Format will be:
mysql://username:password@host:3306/database_name

# Example:
mysql://xyz123:pscale_pw_abc@aws.connect.psdb.cloud:3306/frappe-lms
```

### Option B: Railway MySQL
```bash
# 1. Go to https://railway.app
# 2. Connect GitHub account
# 3. Create "New Project" → "Provision MySQL"
# 4. Copy DATABASE_URL from Variables tab
```

### Option C: AWS RDS (Advanced)
```bash
# 1. AWS Console → RDS
# 2. Create Database → MySQL
# 3. Instance: db.t3.micro (free tier)
# 4. Storage: 20GB
# 5. Enable automated backups
```

## 🖥️ Backend Deployment (VPS/Hostinger)

### Step 1: Choose VPS Provider

**Option A: Hostinger VPS**
```bash
# 1. Go to https://hostinger.com/vps-hosting
# 2. Choose "VPS 1" plan ($5.99/month)
# 3. Select Ubuntu 22.04 LTS
# 4. Choose datacenter near your users
```

**Option B: DigitalOcean**
```bash
# 1. Go to https://digitalocean.com
# 2. Create Droplet
# 3. Choose: Ubuntu 22.04, $6/month plan
# 4. Add SSH key (generate if needed)
```

### Step 2: Initial Server Setup

**Connect to your server:**
```bash
# Replace YOUR_SERVER_IP with actual IP
ssh root@YOUR_SERVER_IP

# First login will ask to change password (Hostinger)
```

**Update system and install dependencies:**
```bash
# Update system
apt update && apt upgrade -y

# Install essential packages
apt install -y curl wget git python3-pip python3-dev python3-venv
apt install -y mariadb-client redis-server nginx supervisor
apt install -y build-essential libffi-dev libbz2-dev libreadline-dev libsqlite3-dev libssl-dev

# Install Node.js 18
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
apt install -y nodejs

# Install Yarn
npm install -g yarn

# Install wkhtmltopdf (for PDF generation)
apt install -y wkhtmltopdf
```

### Step 3: Create Frappe User
```bash
# Create frappe user
useradd -m -s /bin/bash frappe
usermod -aG sudo frappe

# Switch to frappe user
su - frappe
```

### Step 4: Install Frappe Framework

**Install bench (Frappe's deployment tool):**
```bash
# Install bench
pip3 install --user frappe-bench

# Add to PATH
echo 'export PATH=$PATH:~/.local/bin' >> ~/.bashrc
source ~/.bashrc

# Verify installation
bench --version
```

**Create Frappe site:**
```bash
# Initialize bench
bench init frappe-bench --frappe-branch version-15

# Navigate to bench directory
cd frappe-bench

# Create new site (replace with your domain)
bench new-site yourlms.com --db-root-password YOUR_DB_PASSWORD

# Install LMS app
bench get-app lms https://github.com/frappe/lms
bench --site yourlms.com install-app lms

# Set site as default
bench use yourlms.com
```

### Step 5: Configure Production Settings

**Enable production mode:**
```bash
# Enable production mode
bench --site yourlms.com enable-scheduler
bench --site yourlms.com set-maintenance-mode off

# Setup production config
bench setup production frappe --yes

# Setup SSL (after domain setup)
bench setup nginx --yes
bench setup supervisor --yes
```

**Configure database connection:**
```bash
# Edit site config
nano sites/yourlms.com/site_config.json

# Add your managed database credentials:
{
  "db_name": "your_db_name",
  "db_password": "your_db_password",
  "db_host": "your_db_host",
  "db_port": 3306,
  "encryption_key": "your_generated_key",
  "host_name": "https://yourlms.com"
}
```

### Step 6: Setup Nginx Configuration

**Create Nginx config:**
```bash
# Switch back to root
sudo su

# Create nginx config
cat > /etc/nginx/sites-available/yourlms.com << 'EOF'
server {
    listen 80;
    server_name yourlms.com www.yourlms.com;
    
    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    location /socket.io {
        proxy_pass http://127.0.0.1:9000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
    }
}
EOF

# Enable site
ln -s /etc/nginx/sites-available/yourlms.com /etc/nginx/sites-enabled/
nginx -t
systemctl reload nginx
```

## 🎨 Frontend Deployment (Vercel)

### Step 1: Prepare Frontend for Production

**Update frontend configuration:**
```bash
# Local machine - in your frontend directory
cd frontend

# Update vite.config.js for production
nano vite.config.js
```

**Production vite.config.js:**
```javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import path from 'path'
import frappeui from 'frappe-ui/vite'
import { VitePWA } from 'vite-plugin-pwa'

export default defineConfig({
	plugins: [
		frappeui({
			frappeProxy: false, // Disable proxy for production
			lucideIcons: true,
			jinjaBootData: true,
		}),
		vue(),
		VitePWA({
			registerType: 'autoUpdate',
			workbox: {
				cleanupOutdatedCaches: true,
				maximumFileSizeToCacheInBytes: 5 * 1024 * 1024,
			},
			manifest: {
				name: 'Your LMS',
				short_name: 'LMS',
				start_url: '/',
				description: 'Your Learning Management System',
				theme_color: '#0f7159',
				background_color: '#ffffff',
			},
		}),
	],
	server: {
		host: '0.0.0.0',
	},
	define: {
		__BACKEND_URL__: JSON.stringify('https://api.yourlms.com'), // Your API URL
	},
	build: {
		rollupOptions: {
			output: {
				manualChunks: {
					vendor: ['vue', 'vue-router', 'pinia'],
					ui: ['frappe-ui'],
				},
			},
		},
	},
})
```

### Step 2: Update API Calls for Production

**Create environment configuration:**
```javascript
// Create src/config/api.js
const API_BASE_URL = import.meta.env.PROD 
  ? 'https://api.yourlms.com'  // Your backend URL
  : 'http://localhost:8000'    // Local development

export { API_BASE_URL }
```

**Update socket.js for production:**
```javascript
// Update src/socket.js
import { io } from 'socket.io-client'
import { getCachedListResource } from 'frappe-ui/src/resources/listResource'
import { getCachedResource } from 'frappe-ui/src/resources/resources'

const getSocketUrl = () => {
  if (import.meta.env.PROD) {
    return 'https://api.yourlms.com' // Your backend URL
  }
  return `${window.location.protocol}//${window.location.hostname}:9000`
}

export function initSocket() {
	let socket = io(getSocketUrl(), {
		withCredentials: true,
		reconnectionAttempts: 5,
	})
	
	socket.on('refetch_resource', (data) => {
		if (data.cache_key) {
			let resource =
				getCachedResource(data.cache_key) ||
				getCachedListResource(data.cache_key)
			if (resource) {
				resource.reload()
			}
		}
	})
	return socket
}
```

### Step 3: Deploy to Vercel

**Option A: Vercel CLI (Recommended)**
```bash
# Install Vercel CLI
npm i -g vercel

# Login to Vercel
vercel login

# In your frontend directory
cd frontend

# Deploy
vercel

# Follow prompts:
# ? Set up and deploy "frontend"? [Y/n] y
# ? Which scope? [Use arrows] Your Account
# ? Link to existing project? [y/N] n
# ? What's your project's name? frappe-lms-frontend
# ? In which directory is your code located? ./
```

**Option B: GitHub Integration**
```bash
# 1. Push your code to GitHub
git add .
git commit -m "Add production configuration"
git push origin main

# 2. Go to https://vercel.com
# 3. Click "New Project"
# 4. Import from GitHub
# 5. Select your repository
# 6. Configure:
#    - Framework: Vite
#    - Build Command: yarn build
#    - Output Directory: dist
#    - Root Directory: frontend
```

### Step 4: Configure Environment Variables

**In Vercel Dashboard:**
```bash
# Go to Project Settings → Environment Variables
# Add these variables:

VITE_API_BASE_URL=https://api.yourlms.com
VITE_SOCKET_URL=https://api.yourlms.com
NODE_VERSION=18
```

## 🌐 Domain & SSL Configuration

### Step 1: DNS Setup

**Configure DNS at your domain provider:**
```bash
# A Records:
yourlms.com        → YOUR_VPS_IP
www.yourlms.com    → YOUR_VPS_IP
api.yourlms.com    → YOUR_VPS_IP

# CNAME Record (for Vercel):
app.yourlms.com    → cname.vercel-dns.com
```

**Optional: Use Cloudflare for better performance:**
```bash
# 1. Go to https://cloudflare.com
# 2. Add your domain
# 3. Change nameservers at your registrar
# 4. Add DNS records:
#    - A: yourlms.com → YOUR_VPS_IP
#    - A: api.yourlms.com → YOUR_VPS_IP
#    - CNAME: app → cname.vercel-dns.com
# 5. Enable "Proxy status" for caching
```

### Step 2: SSL Certificate Setup

**Install Certbot on VPS:**
```bash
# On your VPS
sudo apt install certbot python3-certbot-nginx

# Get SSL certificate
sudo certbot --nginx -d yourlms.com -d www.yourlms.com -d api.yourlms.com

# Auto-renewal
sudo crontab -e
# Add line:
0 12 * * * /usr/bin/certbot renew --quiet
```

### Step 3: Update Vercel Domain

**In Vercel Dashboard:**
```bash
# 1. Go to Project Settings → Domains
# 2. Add custom domain: app.yourlms.com
# 3. Configure DNS as instructed
# 4. SSL will be automatically configured
```

## 🔄 Final Configuration & Testing

### Step 1: Update Backend CORS

**Configure CORS in Frappe:**
```bash
# On your VPS, edit site config
sudo -u frappe nano /home/frappe/frappe-bench/sites/yourlms.com/site_config.json

# Add CORS settings:
{
  "allow_cors": "app.yourlms.com,yourlms.com",
  "cors_allowed_origins": [
    "https://app.yourlms.com",
    "https://yourlms.com"
  ]
}

# Restart services
sudo supervisorctl restart frappe:*
```

### Step 2: Test the Complete Setup

**Backend API Test:**
```bash
# Test API endpoints
curl https://api.yourlms.com/api/method/ping
curl https://api.yourlms.com/api/method/lms.lms.api.get_user_info
```

**Frontend Test:**
```bash
# Visit your domains:
https://app.yourlms.com     # Frontend
https://api.yourlms.com/lms # Backend
https://yourlms.com         # Main domain
```

**Database Connection Test:**
```bash
# On VPS, test database
sudo -u frappe -s
cd /home/frappe/frappe-bench
bench --site yourlms.com mariadb
# Should connect to your managed database
```

## 📊 Monitoring & Maintenance

### Application Monitoring

**Setup log monitoring:**
```bash
# On VPS - View application logs
tail -f /home/frappe/frappe-bench/logs/web.log
tail -f /home/frappe/frappe-bench/logs/worker.log

# Setup log rotation
sudo nano /etc/logrotate.d/frappe
```

**Create health check endpoints:**
```bash
# Test these URLs regularly:
https://api.yourlms.com/api/method/ping
https://app.yourlms.com
```

### Backup Strategy

**Automated backups:**
```bash
# Create backup script
cat > /home/frappe/backup.sh << 'EOF'
#!/bin/bash
cd /home/frappe/frappe-bench
bench --site yourlms.com backup --with-files
# Upload to cloud storage (S3, Google Drive, etc.)
EOF

chmod +x /home/frappe/backup.sh

# Add to crontab
crontab -e
# Add daily backup at 2 AM:
0 2 * * * /home/frappe/backup.sh
```

### Performance Optimization

**Enable caching:**
```bash
# Install Redis for caching
sudo apt install redis-server
systemctl enable redis-server

# Update site config
{
  "redis_cache": "redis://127.0.0.1:6379/1",
  "redis_queue": "redis://127.0.0.1:6379/2"
}
```

## 🚨 Troubleshooting

### Common Issues & Solutions

**1. Frontend can't connect to backend:**
```bash
# Check CORS configuration
# Verify API_BASE_URL in frontend
# Test with curl from your machine
curl -I https://api.yourlms.com/api/method/ping
```

**2. SSL certificate issues:**
```bash
# Renew certificates
sudo certbot renew
sudo nginx -t
sudo systemctl reload nginx
```

**3. Database connection fails:**
```bash
# Test database connectivity
mysql -h your-db-host -u username -p
# Check site_config.json credentials
```

**4. Site loading slowly:**
```bash
# Check server resources
htop
df -h
# Optimize database
bench --site yourlms.com optimize-database
```

**5. Vercel build fails:**
```bash
# Check build logs in Vercel dashboard
# Verify Node.js version (use 18.x)
# Check package.json dependencies
```

### Emergency Recovery

**Rollback deployment:**
```bash
# Vercel: Use previous deployment
# Backend: Restore from backup
bench --site yourlms.com restore /path/to/backup.sql
```

## 🎯 Go-Live Checklist

### Pre-Launch
- [ ] Domain DNS propagated (24-48 hours)
- [ ] SSL certificates installed and working
- [ ] Database connection stable
- [ ] API endpoints responding
- [ ] Frontend loading from CDN
- [ ] User registration/login working
- [ ] File uploads working
- [ ] Email configuration (if needed)

### Launch Day
- [ ] Monitor server resources
- [ ] Watch application logs
- [ ] Test critical user journeys
- [ ] Have backup ready
- [ ] Monitor website uptime

### Post-Launch
- [ ] Setup monitoring alerts
- [ ] Configure automated backups
- [ ] Plan scaling strategy
- [ ] Document deployment process

---

## 💡 Pro Tips for Beginners

1. **Start Small**: Deploy to staging first with a subdomain like `staging.yourlms.com`

2. **Use Monitoring**: Setup UptimeRobot (free) to monitor your site

3. **Keep Backups**: Always have recent backups before making changes

4. **Monitor Costs**: Set billing alerts on all services

5. **Security**: Change default passwords, use SSH keys, enable firewall

6. **Documentation**: Keep notes of your configuration for future reference

**Estimated Total Setup Time**: 4-6 hours for a beginner
**Total Monthly Cost**: $11-37 depending on traffic and requirements

You now have a production-ready Frappe LMS deployment! 🚀
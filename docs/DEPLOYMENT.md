# FEAT Deployment Guide

## Overview

This comprehensive guide covers deploying the FEAT (Factcheck Explorer Analysis Tool) application in various environments, from local development to production cloud platforms.

## Table of Contents

1. [Local Development](#local-development)
2. [Production Deployment](#production-deployment)
3. [Platform-Specific Guides](#platform-specific-guides)
4. [Configuration](#configuration)
5. [Monitoring and Maintenance](#monitoring-and-maintenance)
6. [Troubleshooting](#troubleshooting)
7. [Security Best Practices](#security-best-practices)

---

## Local Development

### Prerequisites

- Python 3.6 or higher (Python 3.8+ recommended)
- pip package manager
- Git
- 500 MB free disk space
- 2 GB RAM minimum

### Step-by-Step Setup

#### 1. Clone the Repository

```bash
git clone https://github.com/GONZOsint/FEAT.git
cd FEAT
```

#### 2. Create Virtual Environment

**Windows:**
```bash
python -m venv feat
.\feat\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv feat
source feat/bin/activate
```

You should see `(feat)` prefix in your terminal.

#### 3. Install Dependencies

```bash
# Install from requirements.txt
pip install -r requirements.txt

# Install FactCheckExplorer library
pip install git+https://github.com/GONZOsint/factcheckexplorer.git
```

**Expected Installation Time:** 2-5 minutes depending on internet speed

#### 4. Verify Installation

```bash
python -c "import dash; import factcheckexplorer; print('All dependencies installed successfully')"
```

#### 5. Run Development Server

```bash
python app.py
```

**Output:**
```
Dash is running on http://127.0.0.1:8050/

 * Serving Flask app 'app'
 * Debug mode: off
WARNING: This is a development server. Do not use it in a production deployment.
```

#### 6. Access Application

Open your web browser and navigate to:
```
http://127.0.0.1:8050/
```

or
```
http://localhost:8050/
```

#### 7. Deactivate Virtual Environment (when finished)

```bash
deactivate
```

---

## Production Deployment

### Production Checklist

Before deploying to production:

- [ ] Apply security patches from `docs/PATCHES.patch`
- [ ] Set up environment variables
- [ ] Configure WSGI server (Gunicorn)
- [ ] Set up reverse proxy (Nginx/Apache)
- [ ] Enable HTTPS/SSL
- [ ] Configure logging
- [ ] Set up monitoring
- [ ] Configure backup strategy
- [ ] Test error handling
- [ ] Perform security audit
- [ ] Set up rate limiting
- [ ] Configure firewall rules

### Production Requirements

```txt
# requirements-production.txt
requests==2.31.0
dash==2.16.1
dash_bootstrap_components==1.5.0
dash_cytoscape==1.0.0
pandas==1.5.3
plotly==5.20.0
gunicorn==21.2.0
```

### WSGI Server Configuration

#### Using Gunicorn (Recommended)

**Install:**
```bash
pip install gunicorn
```

**Basic Configuration:**
```bash
gunicorn app:server -b 0.0.0.0:8000 -w 4
```

**Recommended Production Configuration:**
```bash
gunicorn app:server \
  --bind 0.0.0.0:8000 \
  --workers 4 \
  --worker-class sync \
  --timeout 120 \
  --keep-alive 5 \
  --max-requests 1000 \
  --max-requests-jitter 50 \
  --log-level info \
  --access-logfile /var/log/feat/access.log \
  --error-logfile /var/log/feat/error.log
```

**Configuration File (gunicorn.conf.py):**
```python
# gunicorn.conf.py
import multiprocessing

# Server socket
bind = "0.0.0.0:8000"
backlog = 2048

# Worker processes
workers = multiprocessing.cpu_count() * 2 + 1
worker_class = "sync"
worker_connections = 1000
timeout = 120
keepalive = 5

# Logging
accesslog = "/var/log/feat/access.log"
errorlog = "/var/log/feat/error.log"
loglevel = "info"

# Process naming
proc_name = "feat"

# Server mechanics
daemon = False
pidfile = "/var/run/feat.pid"
umask = 0
user = None
group = None
tmp_upload_dir = None

# SSL (if terminating SSL at Gunicorn)
# keyfile = "/path/to/keyfile"
# certfile = "/path/to/certfile"

# Restart workers after this many requests (prevents memory leaks)
max_requests = 1000
max_requests_jitter = 50

# Server hooks
def on_starting(server):
    print("FEAT application starting...")

def on_exit(server):
    print("FEAT application shutting down...")
```

**Run with config file:**
```bash
gunicorn app:server -c gunicorn.conf.py
```

#### Using uWSGI (Alternative)

```bash
pip install uwsgi
```

**Configuration (uwsgi.ini):**
```ini
[uwsgi]
module = app:server
master = true
processes = 4
threads = 2
socket = /tmp/feat.sock
chmod-socket = 660
vacuum = true
die-on-term = true
```

**Run:**
```bash
uwsgi --ini uwsgi.ini
```

### Reverse Proxy Configuration

#### Nginx Configuration

**Install Nginx:**
```bash
# Ubuntu/Debian
sudo apt update
sudo apt install nginx

# CentOS/RHEL
sudo yum install nginx
```

**Configuration File (/etc/nginx/sites-available/feat):**
```nginx
upstream feat_app {
    server 127.0.0.1:8000;
}

server {
    listen 80;
    server_name feat.example.com;

    # Redirect HTTP to HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name feat.example.com;

    # SSL configuration
    ssl_certificate /etc/ssl/certs/feat.crt;
    ssl_certificate_key /etc/ssl/private/feat.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Security headers
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Logging
    access_log /var/log/nginx/feat-access.log;
    error_log /var/log/nginx/feat-error.log;

    # Client body size limit
    client_max_body_size 10M;

    # Timeout settings
    proxy_connect_timeout 120s;
    proxy_send_timeout 120s;
    proxy_read_timeout 120s;

    location / {
        proxy_pass http://feat_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # WebSocket support (for Dash callbacks)
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

    location /assets/ {
        alias /path/to/FEAT/assets/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # Rate limiting
    limit_req_zone $binary_remote_addr zone=feat_limit:10m rate=10r/m;
    limit_req zone=feat_limit burst=5 nodelay;
}
```

**Enable site:**
```bash
sudo ln -s /etc/nginx/sites-available/feat /etc/nginx/sites-enabled/
sudo nginx -t  # Test configuration
sudo systemctl restart nginx
```

#### Apache Configuration (Alternative)

```apache
<VirtualHost *:80>
    ServerName feat.example.com
    Redirect permanent / https://feat.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName feat.example.com

    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/feat.crt
    SSLCertificateKeyFile /etc/ssl/private/feat.key

    ProxyPreserveHost On
    ProxyPass / http://127.0.0.1:8000/
    ProxyPassReverse / http://127.0.0.1:8000/

    ErrorLog ${APACHE_LOG_DIR}/feat-error.log
    CustomLog ${APACHE_LOG_DIR}/feat-access.log combined
</VirtualHost>
```

### Systemd Service

Create a systemd service for automatic startup and process management.

**Service File (/etc/systemd/system/feat.service):**
```ini
[Unit]
Description=FEAT - Factcheck Explorer Analysis Tool
After=network.target

[Service]
Type=notify
User=www-data
Group=www-data
WorkingDirectory=/opt/FEAT
Environment="PATH=/opt/FEAT/feat/bin"
ExecStart=/opt/FEAT/feat/bin/gunicorn app:server -c gunicorn.conf.py
ExecReload=/bin/kill -s HUP $MAINPID
KillMode=mixed
TimeoutStopSec=5
PrivateTmp=true
Restart=on-failure
RestartSec=10s

[Install]
WantedBy=multi-user.target
```

**Enable and start service:**
```bash
sudo systemctl daemon-reload
sudo systemctl enable feat
sudo systemctl start feat
sudo systemctl status feat
```

**Useful commands:**
```bash
# View logs
sudo journalctl -u feat -f

# Restart service
sudo systemctl restart feat

# Stop service
sudo systemctl stop feat
```

---

## Platform-Specific Guides

### Render.com (Current Platform)

FEAT is currently deployed on Render.com at https://feat.onrender.com

#### Deployment Steps

1. **Fork/Clone Repository** to your GitHub account

2. **Create Render Account** at https://render.com

3. **Create New Web Service**
   - Click "New +" → "Web Service"
   - Connect your GitHub repository
   - Configure service:
     - **Name:** feat
     - **Environment:** Python 3
     - **Build Command:** `pip install -r requirements.txt && pip install git+https://github.com/GONZOsint/factcheckexplorer.git`
     - **Start Command:** `gunicorn app:server`
     - **Instance Type:** Free or Starter (minimum)

4. **Environment Variables** (if needed)
   - None required for basic deployment

5. **Deploy**
   - Click "Create Web Service"
   - Wait for deployment (5-10 minutes)

#### Render Configuration File (render.yaml)

```yaml
services:
  - type: web
    name: feat
    env: python
    buildCommand: pip install -r requirements.txt && pip install git+https://github.com/GONZOsint/factcheckexplorer.git
    startCommand: gunicorn app:server
    healthCheckPath: /
    envVars:
      - key: PYTHON_VERSION
        value: 3.9.0
```

### Heroku

#### Prerequisites
- Heroku CLI installed
- Heroku account

#### Files Needed

**Procfile:**
```
web: gunicorn app:server
```

**runtime.txt:**
```
python-3.9.18
```

**requirements.txt:**
Already exists, ensure gunicorn is added

#### Deployment Steps

```bash
# Login to Heroku
heroku login

# Create new app
heroku create feat-app-name

# Add buildpack
heroku buildpacks:set heroku/python

# Set environment variables (if needed)
heroku config:set VARIABLE_NAME=value

# Deploy
git push heroku main

# Open app
heroku open

# View logs
heroku logs --tail
```

### AWS Elastic Beanstalk

#### Prerequisites
- AWS account
- EB CLI installed

#### Configuration

**Create .ebextensions/python.config:**
```yaml
option_settings:
  aws:elasticbeanstalk:container:python:
    WSGIPath: app:server
  aws:elasticbeanstalk:environment:proxy:
    ProxyServer: nginx
```

#### Deployment

```bash
# Initialize EB
eb init -p python-3.9 feat

# Create environment
eb create feat-env

# Deploy
eb deploy

# Open application
eb open
```

### Google Cloud Platform (Cloud Run)

#### Dockerfile

```dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt && \
    pip install --no-cache-dir git+https://github.com/GONZOsint/factcheckexplorer.git

COPY . .

EXPOSE 8080

CMD exec gunicorn --bind :$PORT --workers 1 --threads 8 --timeout 0 app:server
```

#### Deployment

```bash
# Build container
gcloud builds submit --tag gcr.io/PROJECT_ID/feat

# Deploy to Cloud Run
gcloud run deploy feat \
  --image gcr.io/PROJECT_ID/feat \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated
```

### DigitalOcean App Platform

#### Configuration (app.yaml)

```yaml
name: feat
services:
- name: web
  github:
    repo: GONZOsint/FEAT
    branch: main
  build_command: pip install -r requirements.txt && pip install git+https://github.com/GONZOsint/factcheckexplorer.git
  run_command: gunicorn app:server
  http_port: 8080
  instance_count: 1
  instance_size_slug: basic-xxs
```

### Docker Deployment

#### Dockerfile

```dockerfile
FROM python:3.9-slim

# Set working directory
WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    git \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt && \
    pip install --no-cache-dir git+https://github.com/GONZOsint/factcheckexplorer.git

# Copy application
COPY . .

# Create non-root user
RUN useradd -m -u 1000 featuser && \
    chown -R featuser:featuser /app
USER featuser

# Expose port
EXPOSE 8050

# Health check
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 \
    CMD python -c "import requests; requests.get('http://localhost:8050')"

# Run application
CMD ["gunicorn", "app:server", "--bind", "0.0.0.0:8050", "--workers", "4"]
```

#### Docker Compose (docker-compose.yml)

```yaml
version: '3.8'

services:
  feat:
    build: .
    ports:
      - "8050:8050"
    environment:
      - PYTHON_ENV=production
    restart: unless-stopped
    volumes:
      - ./logs:/app/logs
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8050"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/ssl:ro
    depends_on:
      - feat
    restart: unless-stopped
```

#### Build and Run

```bash
# Build image
docker build -t feat:latest .

# Run container
docker run -d -p 8050:8050 --name feat-app feat:latest

# Using Docker Compose
docker-compose up -d

# View logs
docker logs -f feat-app

# Stop
docker-compose down
```

---

## Configuration

### Environment Variables

```bash
# Optional environment variables
export PORT=8050              # Port to run on
export WORKERS=4              # Number of Gunicorn workers
export TIMEOUT=120            # Request timeout in seconds
export LOG_LEVEL=info         # Logging level
export MAX_REQUESTS=1000      # Max requests before worker restart
```

### Application Configuration

Modify `app.py` for production:

```python
# Add at top of file
import os

# Production server configuration
if os.environ.get('PRODUCTION'):
    app.run_server(debug=False, host='0.0.0.0', port=int(os.environ.get('PORT', 8050)))
else:
    app.run_server(debug=True)
```

---

## Monitoring and Maintenance

### Logging

**Configure Python logging:**
```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('feat.log'),
        logging.StreamHandler()
    ]
)
```

### Health Checks

**Add health check endpoint:**
```python
@app.server.route('/health')
def health():
    return {'status': 'healthy'}, 200
```

### Monitoring Tools

- **Application Performance:** New Relic, Datadog
- **Error Tracking:** Sentry
- **Uptime Monitoring:** UptimeRobot, Pingdom
- **Log Aggregation:** Logstash, Splunk

### Backup Strategy

```bash
# Backup script
#!/bin/bash
BACKUP_DIR="/backups/feat"
DATE=$(date +%Y%m%d_%H%M%S)

# Backup application
tar -czf $BACKUP_DIR/feat_$DATE.tar.gz /opt/FEAT

# Backup logs
tar -czf $BACKUP_DIR/logs_$DATE.tar.gz /var/log/feat

# Keep only last 30 days
find $BACKUP_DIR -name "*.tar.gz" -mtime +30 -delete
```

---

## Troubleshooting

### Common Issues

#### Port Already in Use
```bash
# Find process using port 8050
lsof -i :8050
# or
netstat -tulpn | grep 8050

# Kill process
kill -9 <PID>
```

#### Module Not Found
```bash
# Reinstall dependencies
pip install -r requirements.txt --force-reinstall
```

#### Permission Denied
```bash
# Fix permissions
sudo chown -R $USER:$USER /path/to/FEAT
chmod -R 755 /path/to/FEAT
```

#### Memory Issues
```bash
# Monitor memory
free -h
# Increase swap if needed
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

### Debug Mode

Enable debug mode in development:
```python
if __name__ == "__main__":
    app.run_server(debug=True)
```

---

## Security Best Practices

1. **HTTPS Only:** Always use SSL/TLS in production
2. **Firewall:** Configure firewall to only allow necessary ports
3. **Updates:** Regularly update dependencies
4. **Secrets:** Never commit secrets to version control
5. **Rate Limiting:** Implement rate limiting to prevent abuse
6. **Input Validation:** Validate all user inputs (see BUG_REPORT.md)
7. **Security Headers:** Configure security headers in reverse proxy
8. **Monitoring:** Monitor for unusual activity
9. **Backups:** Regular automated backups
10. **Access Control:** Implement authentication if needed

---

## Performance Optimization

### Caching

Implement caching for repeated queries:
```python
from flask_caching import Cache

cache = Cache(app.server, config={
    'CACHE_TYPE': 'simple',
    'CACHE_DEFAULT_TIMEOUT': 300
})

@cache.memoize(300)
def fetch_fact_check_data(query, language, num_results):
    # Implementation
    pass
```

### CDN

Use CDN for static assets:
- CloudFlare
- AWS CloudFront
- Fastly

### Database

Consider implementing database for:
- Caching API results
- User management
- Query history

---

## Cost Estimation

### Hosting Costs (Monthly)

| Platform | Free Tier | Paid Tier |
|----------|-----------|-----------|
| Render.com | $0 (750 hours/month) | $7+ |
| Heroku | $0 (550 hours/month) | $7+ |
| AWS EB | 12 months free | $15+ |
| DigitalOcean | $0 | $5+ |
| GCP Cloud Run | Limited free | $10+ |

### Resource Requirements

- **CPU:** 1-2 cores minimum
- **RAM:** 512 MB - 2 GB
- **Disk:** 1 GB minimum
- **Bandwidth:** Depends on usage (typically 10-100 GB/month)

---

## Conclusion

This deployment guide covers various deployment scenarios for FEAT. Choose the platform that best fits your needs and budget. For production deployments, always apply security patches and follow best practices.

For additional support, consult the project documentation or open an issue on GitHub.

---

**Document Version:** 1.0
**Last Updated:** 2025-11-17

# Docker Deployment Guide - Biodata Maker

## 🐳 Overview

This guide will help you deploy the Biodata Maker application using Docker with automatic logging and live user counter functionality.

---

## 📋 Prerequisites

- Docker Engine 20.10+ installed
- Docker Compose 1.29+ installed (optional, but recommended)
- At least 2GB free disk space
- Port 80 available on your host machine

---

## 🚀 Quick Start

### Method 1: Using Docker Compose (Recommended)

```bash
# Build and start the container
docker-compose up -d

# View logs
docker-compose logs -f

# Stop the container
docker-compose down
```

### Method 2: Using Docker Commands

```bash
# Build the Docker image
docker build -t biodata-maker:latest .

# Run the container
docker run -d \
  --name biodata-maker \
  -p 80:80 \
  -v $(pwd)/logs:/var/log/nginx \
  --restart unless-stopped \
  biodata-maker:latest

# View logs
docker logs -f biodata-maker

# Stop the container
docker stop biodata-maker

# Remove the container
docker rm biodata-maker
```

---

## 📁 Project Structure

```
Biodata/
├── Dockerfile              # Multi-stage build configuration
├── docker-compose.yml      # Docker Compose configuration
├── nginx.conf              # Nginx web server configuration
├── .dockerignore          # Files to exclude from Docker build
├── logs/                  # Auto-created directory for logs
│   ├── access.log        # HTTP access logs
│   └── error.log         # Error logs
└── src/                   # Application source code
```

---

## 📊 Features

### ✅ Implemented Features

1. **Multi-stage Docker Build**
   - Stage 1: Build React application with Node.js
   - Stage 2: Serve with Nginx (smaller final image)

2. **Automatic Logging**
   - **access.log**: All HTTP requests with detailed information
   - **error.log**: Server errors and warnings
   - Logs are persisted on host machine in `./logs/` directory

3. **Live User Counter**
   - Displays online users at the bottom of the website
   - Starts at 100 users
   - Updates every 3 seconds with realistic fluctuations
   - Range: 95-250 users

4. **Health Checks**
   - Automatic container health monitoring
   - Endpoint: `http://localhost/health`

5. **Optimizations**
   - Gzip compression enabled
   - Static asset caching (1 year)
   - HTML caching disabled for dynamic content
   - Security headers included

---

## 🔧 Configuration

### Environment Variables

Edit `docker-compose.yml` to customize:

```yaml
environment:
  - TZ=Asia/Kolkata  # Change timezone if needed
```

### Nginx Configuration

Edit `nginx.conf` to customize:

- **Log format**: Line 19-23
- **Gzip settings**: Line 35-42
- **Cache settings**: Line 60-64
- **Port**: Line 46 (default: 80)

### Live Counter Settings

Edit `src/components/LiveCounter.tsx`:

```typescript
const [onlineUsers, setOnlineUsers] = useState(100);  // Initial count
const change = Math.floor(Math.random() * 9) - 3;    // Change rate
if (newCount < 95) newCount = 95;                     // Minimum users
if (newCount > 250) newCount = 250;                   // Maximum users
}, 3000);                                             // Update interval (ms)
```

---

## 📝 Viewing Logs

### Real-time Logs (Follow mode)

```bash
# Using Docker Compose
docker-compose logs -f

# Using Docker
docker logs -f biodata-maker

# View only access logs
tail -f logs/access.log

# View only error logs
tail -f logs/error.log
```

### Log File Location

Logs are stored in the `./logs/` directory:

```
logs/
├── access.log    # HTTP requests, status codes, response times
└── error.log     # Server errors, warnings, critical issues
```

### Log Format

Access log format:
```
IP - User [Time] "Request" Status Bytes "Referer" "User-Agent" "X-Forwarded-For" rt=RequestTime uct=UpstreamConnectTime uht=UpstreamHeaderTime urt=UpstreamResponseTime
```

Example:
```
172.17.0.1 - - [11/Jan/2025:12:00:00 +0530] "GET / HTTP/1.1" 200 1234 "-" "Mozilla/5.0..." "-" rt=0.001 uct="-" uht="-" urt="-"
```

---

## 🎯 Accessing the Application

Once running, access the application at:

- **Homepage**: http://localhost/
- **Health Check**: http://localhost/health
- **Biodata Creator**: http://localhost/create-biodata

---

## 🔍 Monitoring

### Check Container Status

```bash
# Using Docker Compose
docker-compose ps

# Using Docker
docker ps | grep biodata-maker
```

### Check Container Health

```bash
# Using Docker
docker inspect --format='{{.State.Health.Status}}' biodata-maker
```

### Resource Usage

```bash
# CPU and Memory usage
docker stats biodata-maker
```

---

## 🛠️ Troubleshooting

### Container Won't Start

```bash
# Check logs for errors
docker-compose logs

# Check if port 80 is already in use
netstat -an | grep :80

# Use different port (edit docker-compose.yml)
ports:
  - "8080:80"  # Change 80 to 8080
```

### Access Logs Not Appearing

```bash
# Ensure logs directory exists and has proper permissions
mkdir -p logs
chmod 755 logs

# Restart container
docker-compose restart
```

### Live Counter Not Working

- Check browser console for JavaScript errors
- Ensure JavaScript is enabled in browser
- Clear browser cache and reload

### Build Fails

```bash
# Clean build with no cache
docker-compose build --no-cache

# Check Node.js version compatibility
docker run --rm node:18-alpine node --version
```

---

## 🔄 Updating the Application

```bash
# Pull latest changes from Git
git pull

# Rebuild and restart
docker-compose up -d --build

# Or using Docker commands
docker build -t biodata-maker:latest .
docker stop biodata-maker
docker rm biodata-maker
docker run -d --name biodata-maker -p 80:80 -v $(pwd)/logs:/var/log/nginx biodata-maker:latest
```

---

## 🗑️ Cleanup

### Remove Container and Logs

```bash
# Using Docker Compose
docker-compose down
rm -rf logs/

# Using Docker
docker stop biodata-maker
docker rm biodata-maker
docker rmi biodata-maker:latest
rm -rf logs/
```

### Remove All Unused Docker Resources

```bash
docker system prune -a --volumes
```

---

## 📈 Performance Tips

1. **Increase Worker Connections** (nginx.conf):
   ```nginx
   worker_connections  2048;  # Default: 1024
   ```

2. **Enable HTTP/2** (requires SSL):
   ```nginx
   listen 443 ssl http2;
   ```

3. **Adjust Cache Times**:
   ```nginx
   expires 2y;  # Increase cache duration
   ```

4. **Monitor Logs**:
   ```bash
   # Rotate logs to prevent disk space issues
   logrotate /etc/logrotate.d/nginx
   ```

---

## 🔒 Security Recommendations

1. **Use HTTPS** (Add SSL certificate)
2. **Configure firewall** (Allow only necessary ports)
3. **Regular updates** (Keep Docker and base images updated)
4. **Limit log size** (Implement log rotation)
5. **Use secrets** for sensitive data (if any)

---

## 📞 Support

For issues or questions:
- **Email**: ai4studio@gmail.com
- **Phone**: +91 9015649879
- **Website**: https://biodata.ai4studio.com

---

## 📄 License

© 2025 Biodata Studio - AI4Studio. All rights reserved.

---

## 🎉 Success Indicators

After deployment, verify:

- ✅ Container is running: `docker ps`
- ✅ Health check passes: `curl http://localhost/health`
- ✅ Homepage loads: `curl http://localhost/`
- ✅ Logs are being generated: `ls -lh logs/`
- ✅ Live counter is visible at bottom of webpage
- ✅ User count updates every 3 seconds

---

**Happy Deploying! 🚀**


# Docker Deployment for Windows - Biodata Maker

## 🪟 Windows PowerShell Commands

### Quick Start

#### Using Docker Compose (Recommended)

```powershell
# Build and start the container
docker-compose up -d

# View logs (follow mode)
docker-compose logs -f

# Stop the container
docker-compose down
```

#### Using Docker Commands

```powershell
# Build the Docker image
docker build -t biodata-maker:latest .

# Create logs directory
New-Item -ItemType Directory -Force -Path .\logs

# Run the container
docker run -d `
  --name biodata-maker `
  -p 80:80 `
  -v ${PWD}\logs:/var/log/nginx `
  --restart unless-stopped `
  biodata-maker:latest

# View logs
docker logs -f biodata-maker

# Stop the container
docker stop biodata-maker

# Remove the container
docker rm biodata-maker
```

---

## 📝 Viewing Logs on Windows

### Real-time Logs

```powershell
# Using Docker Compose
docker-compose logs -f

# Using Docker
docker logs -f biodata-maker

# View access logs (requires PowerShell)
Get-Content .\logs\access.log -Wait -Tail 50

# View error logs
Get-Content .\logs\error.log -Wait -Tail 50
```

### Log File Location

```
C:\Users\admin\Downloads\Biodata\logs\
├── access.log
└── error.log
```

---

## 🔍 Monitoring

### Check Container Status

```powershell
# List running containers
docker ps

# Check specific container
docker ps | Select-String "biodata-maker"

# Container details
docker inspect biodata-maker
```

### Check Container Health

```powershell
docker inspect --format='{{.State.Health.Status}}' biodata-maker
```

### Resource Usage

```powershell
docker stats biodata-maker
```

---

## 🛠️ Troubleshooting

### Port Already in Use

```powershell
# Check what's using port 80
netstat -ano | findstr :80

# Kill the process (replace PID with actual process ID)
taskkill /PID <PID> /F

# Or use different port in docker-compose.yml
# Change: - "8080:80"
```

### Logs Directory Issues

```powershell
# Create logs directory with proper permissions
New-Item -ItemType Directory -Force -Path .\logs

# Check permissions
Get-Acl .\logs | Format-List
```

### Container Won't Start

```powershell
# Check logs
docker-compose logs

# Rebuild without cache
docker-compose build --no-cache

# Remove old containers
docker rm -f biodata-maker
```

---

## 🔄 Updating

```powershell
# Stop and remove existing container
docker-compose down

# Rebuild with latest changes
docker-compose up -d --build

# Or using Docker commands
docker stop biodata-maker
docker rm biodata-maker
docker build -t biodata-maker:latest .
docker run -d --name biodata-maker -p 80:80 -v ${PWD}\logs:/var/log/nginx biodata-maker:latest
```

---

## 🗑️ Cleanup

```powershell
# Stop and remove container
docker-compose down

# Remove logs
Remove-Item -Recurse -Force .\logs

# Remove Docker image
docker rmi biodata-maker:latest

# Clean all unused Docker resources
docker system prune -a --volumes
```

---

## 🎯 Access URLs

After deployment:

- Homepage: http://localhost/
- Health Check: http://localhost/health
- Biodata Creator: http://localhost/create-biodata

---

## ✅ Verify Deployment

```powershell
# Check container is running
docker ps | Select-String "biodata-maker"

# Test health endpoint
Invoke-WebRequest -Uri http://localhost/health

# Test homepage
Invoke-WebRequest -Uri http://localhost/

# Check logs exist
Get-ChildItem .\logs

# View log file size
Get-ChildItem .\logs | Format-Table Name, Length, LastWriteTime
```

---

## 📊 Live Counter

The live user counter:
- Appears at the bottom of the homepage
- Starts at 100 users
- Updates every 3 seconds
- Fluctuates between 95-250 users
- Shows green pulsing indicator for online status

---

## 💡 Tips for Windows Users

1. **Use PowerShell** (not CMD) for better compatibility
2. **Run as Administrator** if you encounter permission issues
3. **Docker Desktop** should be running before executing commands
4. **WSL2** backend is recommended for better performance
5. **Firewall** - Allow Docker Desktop through Windows Firewall

---

## 🐛 Common Issues

### "Cannot connect to Docker daemon"
- Ensure Docker Desktop is running
- Restart Docker Desktop

### "Port is already allocated"
- Change port in docker-compose.yml
- Or stop the service using port 80 (IIS, Apache, etc.)

### "Access denied" errors
- Run PowerShell as Administrator
- Check Docker Desktop settings

### Logs not generating
- Ensure logs directory exists: `New-Item -ItemType Directory -Force -Path .\logs`
- Check container is running: `docker ps`
- Restart container: `docker-compose restart`

---

## 📞 Support

Email: ai4studio@gmail.com  
Phone: +91 9015649879  
Website: https://biodata.ai4studio.com

---

**Happy Deploying on Windows! 🪟🚀**


# Duplicati Auto Backup

A Docker-based automated backup solution using [Duplicati](https://www.duplicati.com/), designed for easy deployment on any server. This setup provides a web-based interface to manage encrypted, compressed, and incremental backups to various storage backends.

## 📋 Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Usage](#usage)
- [Backup Destinations](#backup-destinations)
- [Scheduling Backups](#scheduling-backups)
- [Restoring Data](#restoring-data)
- [Troubleshooting](#troubleshooting)
- [Security Considerations](#security-considerations)
- [Docker Swarm Deployment](#docker-swarm-deployment)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

- **Easy Deployment**: Simple Docker Compose setup for quick deployment
- **Web Interface**: Accessible web UI on port 8200
- **Encrypted Backups**: Built-in encryption for secure data storage
- **Multiple Destinations**: Support for cloud storage, FTP, SFTP, S3, Google Drive, and more
- **Incremental Backups**: Efficient storage with incremental backup capabilities
- **Scheduled Backups**: Automated backup scheduling
- **Resource Limits**: Configurable CPU and memory limits
- **Auto-restart**: Container automatically restarts unless manually stopped

## 🔧 Prerequisites

Before you begin, ensure you have the following installed on your server:

- [Docker](https://docs.docker.com/get-docker/) (version 20.10 or later)
- [Docker Compose](https://docs.docker.com/compose/install/) (version 2.0 or later)
- At least 1GB of available RAM
- Sufficient disk space for backups and configuration

## 🚀 Quick Start

1. **Clone the repository**

```bash
git clone https://github.com/yourusername/duplicati_auto_backup.git
cd duplicati_auto_backup
```

2. **Create environment file**

Create a `.env` file in the project root with the following variables:

```bash
# Timezone (default: Asia/Tehran)
TZ=America/New_York

# Encryption key for Duplicati settings (generate a secure random string)
SETTINGS_ENCRYPTION_KEY=your_secure_random_key_here

# Web interface password
WEBSERVICE_PASSWORD=your_secure_password_here

# Source data path on host (the data you want to backup)
SOURCE_DATA_PATH=/path/to/your/data

# Container data path (mount point inside container)
CONTAINER_DATA_PATH=/data
```

3. **Generate secure keys**

For `SETTINGS_ENCRYPTION_KEY`, generate a strong random key:

```bash
# Linux/macOS
openssl rand -base64 32

# Or using Python
python3 -c "import secrets; print(secrets.token_urlsafe(32))"

# Windows PowerShell
[Convert]::ToBase64String((1..32 | ForEach-Object { Get-Random -Minimum 0 -Maximum 256 }))
```

4. **Start the service**

```bash
docker-compose up -d
```

5. **Access the web interface**

Open your browser and navigate to:

```
http://your-server-ip:8200
```

Login with the password you set in `WEBSERVICE_PASSWORD`.

## ⚙️ Configuration

### Environment Variables

| Variable                  | Description                                    | Default       | Required |
| ------------------------- | ---------------------------------------------- | ------------- | -------- |
| `TZ`                      | Timezone for the container                     | `Asia/Tehran` | No       |
| `SETTINGS_ENCRYPTION_KEY` | Encryption key for Duplicati settings database | -             | **Yes**  |
| `WEBSERVICE_PASSWORD`     | Password for web interface access              | -             | **Yes**  |
| `SOURCE_DATA_PATH`        | Host path to data you want to backup           | -             | **Yes**  |
| `CONTAINER_DATA_PATH`     | Mount point inside container                   | `/data`       | No       |

### Volume Mappings

- `./duplicati_config:/config` - Stores Duplicati configuration and database
- `${SOURCE_DATA_PATH}:${CONTAINER_DATA_PATH}:ro` - Your source data (mounted read-only)

### User Permissions

The container runs with:

- `PUID=1000` - User ID
- `PGID=1000` - Group ID

If you need different permissions, modify these values in `docker-compose.yml`:

```yaml
environment:
  - PUID=1001 # Change to your user ID
  - PGID=1001 # Change to your group ID
```

To find your user/group ID on Linux:

```bash
id -u  # User ID
id -g  # Group ID
```

## 📖 Usage

### Initial Setup

1. **Access the Web Interface**: Navigate to `http://your-server-ip:8200`

2. **First Login**: Enter the password you configured in `WEBSERVICE_PASSWORD`

3. **Add a Backup Job**:
   - Click "Add backup"
   - Choose your backup destination (see [Backup Destinations](#backup-destinations))
   - Configure encryption (highly recommended)
   - Select source data from `${CONTAINER_DATA_PATH}`
   - Set backup schedule
   - Save and run

### Managing Multiple Backup Sources

To backup multiple directories, you can:

**Option 1: Add multiple volume mounts in `docker-compose.yml`**

```yaml
volumes:
  - ./duplicati_config:/config
  - /path/to/data1:/data1:ro
  - /path/to/data2:/data2:ro
  - /path/to/data3:/data3:ro
```

**Option 2: Mount parent directory and select subdirectories in Duplicati**

```yaml
volumes:
  - ./duplicati_config:/config
  - /home:/data/home:ro
```

## 🌐 Backup Destinations

Duplicati supports numerous backup destinations:

### Cloud Storage

- **Amazon S3** - AWS and S3-compatible services
- **Google Drive** - Personal and Workspace accounts
- **Microsoft OneDrive** - Personal and Business accounts
- **Dropbox** - Cloud storage
- **Backblaze B2** - Cost-effective cloud storage
- **Wasabi** - High-performance cloud storage

### File Transfer Protocols

- **FTP/FTPS** - Standard file transfer
- **SFTP (SSH)** - Secure file transfer
- **WebDAV** - HTTP-based file transfer

### Local/Network Storage

- **Local folder** - Direct filesystem access
- **Network share** - SMB/CIFS shares
- **Rclone** - Support for 40+ cloud providers

### Configuration Example (S3)

1. In Duplicati web interface, choose "Amazon S3" as destination
2. Enter your credentials:
   - AWS Access Key ID
   - AWS Secret Access Key
   - Bucket name
   - Region
3. Test connection
4. Configure encryption passphrase
5. Set retention policy

## 📅 Scheduling Backups

In the Duplicati web interface:

1. Go to your backup job settings
2. Click on "Schedule" section
3. Choose frequency:
   - Run once
   - Run at specific time
   - Run repeatedly (hourly, daily, weekly, monthly)
4. Set retention policy (how many backups to keep)

**Example Schedule**:

- **Daily backups**: 2 AM every day, keep last 30 backups
- **Weekly backups**: Sunday 3 AM, keep last 12 weeks
- **Monthly backups**: 1st day of month, keep last 12 months

## 🔄 Restoring Data

### From Web Interface

1. Go to "Restore" in Duplicati web interface
2. Select backup job
3. Choose restore point (date/time)
4. Select files/folders to restore
5. Choose restore location
6. Click "Restore"

### Command Line Restore

If the web interface is unavailable:

```bash
docker exec -it duplicati duplicati-cli restore \
  "file:///config/backups" \
  --restore-path=/data/restore \
  --encryption-passphrase=YOUR_PASSPHRASE
```

## 🔍 Troubleshooting

### Container Won't Start

**Check logs**:

```bash
docker-compose logs duplicati
```

**Common issues**:

- Missing environment variables in `.env` file
- Invalid path in `SOURCE_DATA_PATH`
- Port 8200 already in use

### Can't Access Web Interface

1. **Check if container is running**:

```bash
docker ps | grep duplicati
```

2. **Check firewall rules**:

```bash
# Linux
sudo ufw allow 8200/tcp

# Windows (PowerShell as Admin)
New-NetFirewallRule -DisplayName "Duplicati" -Direction Inbound -LocalPort 8200 -Protocol TCP -Action Allow
```

3. **Verify port mapping**:

```bash
docker port duplicati
```

### Permission Denied Errors

If you see permission errors accessing data:

1. Check PUID/PGID match your user:

```bash
ls -ln /path/to/your/data
```

2. Update `docker-compose.yml` with correct IDs

3. Restart container:

```bash
docker-compose restart
```

### Backup Fails

- Check available disk space
- Verify destination credentials
- Check network connectivity
- Review logs in Duplicati web interface
- Ensure no files are locked/in-use

### Out of Memory

Increase memory limit in `docker-compose.yml`:

```yaml
deploy:
  resources:
    limits:
      memory: 2G # Increase from 1G
```

Then restart:

```bash
docker-compose down
docker-compose up -d
```

## 🔒 Security Considerations

### Important Security Practices

1. **Strong Passwords**: Use strong, unique passwords for `WEBSERVICE_PASSWORD`

2. **Encryption**: Always enable encryption for your backups with a strong passphrase

3. **Secure .env File**:

```bash
chmod 600 .env  # On Linux/macOS
```

4. **HTTPS Access**: For remote access, use a reverse proxy with HTTPS:

   - [Nginx](https://nginx.org/)
   - [Caddy](https://caddyserver.com/)
   - [Traefik](https://traefik.io/)

5. **Network Security**: Consider restricting access:

```yaml
ports:
  - "127.0.0.1:8200:8200" # Only localhost
```

Then use SSH tunneling:

```bash
ssh -L 8200:localhost:8200 user@your-server
```

6. **Regular Updates**: Keep Docker image updated:

```bash
docker-compose pull
docker-compose up -d
```

7. **Backup Your Config**: Regularly backup `./duplicati_config` directory

## 🐳 Docker Swarm Deployment

The included `docker-compose.yml` has resource limits that work with Docker Swarm.

### Deploy to Swarm

1. **Initialize Swarm** (if not already):

```bash
docker swarm init
```

2. **Create secrets**:

```bash
echo "your_encryption_key" | docker secret create duplicati_encryption_key -
echo "your_webservice_password" | docker secret create duplicati_password -
```

3. **Deploy stack**:

```bash
docker stack deploy -c docker-compose.yml duplicati
```

### Check Status

```bash
docker stack services duplicati
docker service logs duplicati_duplicati
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- [Duplicati](https://www.duplicati.com/) - The excellent open-source backup software
- [LinuxServer.io](https://www.linuxserver.io/) - For maintaining the Docker image

## 📞 Support

If you encounter any issues or have questions:

1. Check the [Troubleshooting](#troubleshooting) section
2. Review [Duplicati Documentation](https://duplicati.readthedocs.io/)
3. Open an issue in this repository
4. Visit [Duplicati Forum](https://forum.duplicati.com/)

---

**Note**: Remember to keep your `.env` file secure and never commit it to version control. A `.env.example` template is provided for reference.

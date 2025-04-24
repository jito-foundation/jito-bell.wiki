# Jito-Bell Deployment Guide

This guide covers how to deploy the Jito-Bell notification system on a production server using systemd for service management.

## Prerequisites

- Linux server
- Root or sudo access
- Rust toolchain installed

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/jito-foundation/jito-bell.git
cd jito-bell
```

### 2. Build the Application

```bash
cargo build --release
```



## Systemd Service Configuration

### Create a Service File

Create a systemd service file at `/etc/systemd/system/jito-bell.service`:

```
[Unit]
Description=Jito Bell Notification Service
After=network.target

[Service]
Type=simple
User=
Group=
WorkingDirectory=/opt/jito-bell
ExecStart=/opt/jito-bell/jito-bell
Restart=always
RestartSec=10
Environment=RUST_LOG=info
Environment=ENDPOINT=
Environment=X_TOKEN=
Environment=ACCOUNT_INCLUDE=SPoo1Ku8WFXoNDMHPsrGSTSG1Y47rzgn41SLUNakuHy
Environment=CONFIG_FILE=./jito_bell_config.yaml
```

### Enable and Start the Service

```bash
sudo systemctl daemon-reload
sudo systemctl enable jito-bell
sudo systemctl start jito-bell
```

## Monitoring the Service

### Check Service Status

```bash
sudo systemctl status jito-bell
```

### View Logs

#### Application Logs

```bash
# View application log files
sudo tail -f /var/log/jito-bell/app.log
```

#### Service Logs

```bash
# View systemd journal logs
sudo journalctl -u jito-bell

# Follow logs in real-time
sudo journalctl -u jito-bell -f

# Show logs since the last boot
sudo journalctl -u jito-bell -b
```

### Check if Process is Running

```bash
# Check process list
ps aux | grep jito-bell

# Check resource usage
top -p $(pgrep -f jito-bell)
```


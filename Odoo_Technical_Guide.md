# Odoo 18 Installation & Management Guide (Markdown Wiki Format)

## Overview

This markdown guide documents the full installation, configuration, security, and backup process for **Odoo 18** on **Ubuntu 24.04 LTS**. It's designed for DevOps and system administrators to follow step-by-step and can be published to Azure DevOps (AzDo) Wiki.

---

## Minimum System Requirements

* **CPU**: 2+ cores
* **RAM**: 4 GB+
* **Storage**: 50–100 GB SSD
* **Operating System**: Ubuntu 24.04 LTS
* **Database**: PostgreSQL (automated backup support to Azure Blob)

---

## Installation Procedure

### Step 1: Initial Setup

```bash
sudo su
python3 --version
sudo apt update && sudo apt upgrade -y
```

### Step 2: Install Dependencies

```bash
sudo apt install git python3-pip libldap2-dev libpq-dev libsasl2-dev python3-venv -y
```

### Step 3: Install PostgreSQL

```bash
sudo apt install postgresql postgresql-client -y
```

### Step 4: Create PostgreSQL Role for Odoo

```bash
su - postgres -c "createuser -s odoo18"
su postgres
psql
ALTER ROLE odoo18 WITH PASSWORD 'odoo18';
```

> Press `CTRL+D` twice to exit.

### Step 5: Create System User

```bash
sudo useradd -m -d /opt/odoo18 -U -r -s /bin/bash odoo18
```

### Step 6: Clone Odoo Source Code

```bash
cd /opt/odoo18
git clone https://www.github.com/odoo/odoo --depth 1 --branch 18.0 --single-branch odoo
```

### Step 7: Setup Python Virtual Environment

```bash
cd /opt/odoo18
python3 -m venv odoo-venv
source odoo-venv/bin/activate
```

### Step 8: Install Python Requirements

```bash
pip install -r odoo/requirements.txt
```

### Step 9: Create Configuration File

```bash
cd odoo/debian
nano odoo.conf
```

Paste:

```ini
[options]
db_user = odoo18
db_password = yourpassword
addons_path = /opt/odoo18/odoo/addons
```

###  Step 10: Run Odoo

```bash
sudo su odoo18
cd /opt/odoo18
source odoo-venv/bin/activate
cd odoo
python3 odoo-bin -c debian/odoo.conf
```

### Step 11: Access the Web UI

Open browser:

```
http://<your-server-ip>
```

---

## Firewall & HTTPS

### Step 1: Enable UFW Firewall

```bash
sudo ufw allow ssh
sudo ufw allow 8069/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

### Step 2: Setup NGINX with Certbot

```bash
sudo apt install nginx certbot python3-certbot-nginx -y
sudo certbot --nginx -d yourdomain -d www.yourdomain
```

#### NGINX Config Example

```nginx
server {
    listen 443 ssl;
    server_name yourdomain;

    access_log /var/log/nginx/odoo_access.log;
    error_log /var/log/nginx/odoo_error.log;

    ssl_certificate /etc/letsencrypt/live/yourdomain/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    location / {
        proxy_pass http://127.0.0.1:8069;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

server {
    listen 443 ssl;
    server_name www.yourdomain;
    return 301 https://yourdomain$request_uri;
}

server {
    listen 80;
    server_name yourdomain www.yourdomain;
    return 301 https://yourdomain$request_uri;
}
```

```bash
sudo ln -s /etc/nginx/sites-available/yourdomain /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

---

## Backup & Restore

### Step 1: Install AzCopy

```bash
wget https://aka.ms/downloadazcopy-v10-linux
tar -xvf downloadazcopy-v10-linux
cd azcopy_linux_amd64_*/
sudo cp azcopy /usr/bin/
azcopy --version
```

### Step 2: Manual Backup

```bash
sudo -u postgres pg_dump odoo18 > ~/odoo_db_$(date +%F).sql
```

###  Step 3: Upload to Azure Blob

```bash
azcopy copy "~/odoo_db_$(date +%F).sql" "https://<account>.blob.core.windows.net/<container>?<SAS_token>"
```

### Step 4: Automate with Cron

Create script:

```bash
sudo nano /usr/local/bin/odoo_backup_to_azure.sh
```

Script content:

```bash
#!/bin/bash
DB_NAME="odoo18"
BACKUP_DATE=$(date +%F)
BACKUP_PATH="/root/odoo_db_${BACKUP_DATE}.sql"
AZURE_URL="<your_sas_url>"

sudo -u postgres pg_dump $DB_NAME > $BACKUP_PATH
azcopy copy "$BACKUP_PATH" "$AZURE_URL"
find /root -name "odoo_db_*.sql" -type f -mtime +7 -exec rm {} ;
```

Then schedule with cron:

```bash
sudo chmod +x /usr/local/bin/odoo_backup_to_azure.sh
sudo crontab -e
```

Cron job line:

```cron
0 15 * * * /usr/local/bin/odoo_backup_to_azure.sh >> /var/log/odoo_backup.log 2>&1
```

###  Step 5: Restore Database

```bash
azcopy copy "https://<account>.blob.core.windows.net/<container>/odoo_db_2025-06-04.sql?<SAS_token>" "/tmp/odoo_restore.sql"

sudo -u postgres psql -c "SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE datname = 'odoo18' AND pid <> pg_backend_pid();"
sudo -u postgres psql -c "DROP DATABASE IF EXISTS odoo18;"
sudo -u postgres psql -c "CREATE DATABASE odoo18;"
sudo -u postgres psql -c "CREATE ROLE odoo18 WITH LOGIN PASSWORD 'your_password';"
sudo -u postgres psql odoo18 < /tmp/odoo_restore.sql
```

---

##  Security Best Practices

### Disable Public Database Listing

```ini
[options]
list_db = False
```

### Harden PostgreSQL Access

```bash
sudo nano /etc/postgresql/*/main/pg_hba.conf
```

Ensure local auth:

```
local   all             all                                     peer
```

Restart service:

```bash
sudo systemctl restart postgresql
```

---

## Admin Notes

* Regularly update system and Python packages
* Store logs and backups securely
* Rotate SAS tokens every 30–60 days

---


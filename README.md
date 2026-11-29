# LoneBackup

A simple single executable tool to back up your MySQL/MariaDB databases to Azure Blob Storage.

Purpose: no docker requirement, deploy anywhere, simple configuration

## Quick start

SSH to your server

```bash
mkdir -p /var/lonebackup && cd "$_"

# Get the latest release
wget https://github.com/baltuonis/lonebackup/releases/download/v1.0.3/lonebackup-x64
chmod +x lonebackup-x64

# Get sample config
wget https://raw.githubusercontent.com/baltuonis/lonebackup/refs/heads/master/LoneBackup.App/config.json
# Only readable by root
chmod 600 config.json

# Edit config
sudo vim config.json
```

Storage options in `config.json`:

- `Storage:AccessTier` - blob access tier for uploaded archives: `Hot`, `Cool` (default), `Cold` or `Archive`
  ([access tiers](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview)). Cool/Cold blobs
  are billed for a minimum of 30/90 days, so keep `DeleteOlderThanDays` at or above that.
- `Storage:DeleteOlderThanDays` - delete archives older than N days (only inside `AzureStorageFolder`); 0 disables.

Run backup manually (validate everything works)

```bash
./lonebackup-x64 
```

Then create a cron entry

```bash
sudo crontab -e
```

```crontab
# https://crontab.guru/
5 1 * * * cd /var/lonebackup && ./lonebackup-x64
```

## Docker deployment

Use docker when having dependency problems on remote machines (old servers):

```bash
wget https://github.com/baltuonis/lonebackup/releases/download/v1.0.3/lonebackup-x64
chmod +x lonebackup-x64
wget https://raw.githubusercontent.com/baltuonis/lonebackup/refs/heads/master/LoneBackup.App/config.json
wget -O Dockerfile https://raw.githubusercontent.com/baltuonis/lonebackup/refs/heads/master/Dockerfile-remote

sudo vim config.json

docker build -t lonebackup . 
# Test
docker run --rm --network host lonebackup:latest 
```


Cron config

```bash
sudo crontab -e

0 8-23 * * * cd /var/lonebackup/ && docker run --rm --network host lonebackup 
```

### Docker upgrade

```bash
wget -O lonebackup-x64 https://github.com/baltuonis/lonebackup/releases/download/v1.0.3/lonebackup-x64
chmod +x lonebackup-x64

docker build -t lonebackup . 
```

## TODO:

1. Push status to Telegram channel
2. USE SAS tokens instead of conn string
3. Backup folders
4. App Insights logging
5. Pull credentials from Azure AppConfig/KeyVault

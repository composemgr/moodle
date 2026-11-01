## 👋 Welcome to Moodle 🎓

The world's most popular open-source learning platform

## 📋 Description

Moodle is an open-source learning management system used for online courses,
classroom management, and e-learning. This stack runs the official
`moodlehq/moodle-php-apache` image, which serves Moodle from Apache behind a
MariaDB database.

## 🚀 Services

- **app**: moodlehq/moodle-php-apache:8.4-bookworm

### Infrastructure Components

- **db**: MariaDB database

## 📦 Installation

### Option 1: Quick Install
```bash
curl -q -LSsf "https://raw.githubusercontent.com/composemgr/moodle/main/docker-compose.yaml" -o compose.yml
```

### Option 2: Git Clone
```bash
git clone "https://github.com/composemgr/moodle" ~/.local/srv/docker/moodle
cd ~/.local/srv/docker/moodle
cp default.env .env
docker compose --env-file .env up -d
```

### Option 3: Using composemgr
```bash
composemgr install moodle
```

## 🔧 Configuration

### Environment Variables

```shell
TZ=America/New_York
APP_ORG_NAME=Moodle
DB_CREATE_DATABASE_NAME=moodle
DB_USER_NAME=moodle
DB_USER_PASS=replace-with-a-random-password
DB_ADMIN_PASS=replace-with-a-random-password
```

The Moodle admin account is created by the installer on first start, not by
this stack.

See `docker-compose.yaml` for complete list of configurable options.

### Environment Files

`default.env.sample` holds the full set of variables and is copied to `.env`
before starting the stack:

```bash
cp default.env .env
docker compose --env-file .env up -d
```

`app.env.sample` holds the app-specific overrides and is copied to `app.env`:

```bash
cp app.env.sample app.env
```

`composemgr up` applies `app.env` and `default.env` automatically. Raw
`docker compose` commands need `--env-file .env` to pick up the same values.

### Reverse Proxy

Three standalone compose files ship in this repo:

| File | Use |
|------|-----|
| `docker-compose.yaml` | Default, published on `172.17.0.1:64260` |
| `docker-compose.traefik.yaml` | Behind an existing external `traefik` network |
| `docker-compose.tunnel.yaml` | Behind an existing external `cloudflare` tunnel network |

```bash
docker compose -f docker-compose.traefik.yaml --env-file .env up -d
```

## 🌐 Access

- **Web Interface**: http://172.17.0.1:64260

### First Start

The image ships an empty document root. On first boot Moodle installs itself
into `./volumes/data/moodle`, which takes a few minutes. Watch it with
`docker compose --env-file .env logs -f app`, then open the access URL to run
the installer and create the admin account. On later starts the installer is
skipped automatically.

## 📂 Volumes

- `./volumes/data/moodle` - Moodle installation and application code
- `./volumes/data/moodledata` - Moodle data directory, the real site content
- `./volumes/db/mariadb/moodle` - Database data

The image ships an empty document root, so Moodle itself is installed on first
start rather than being pre-baked into the image.

## 🔐 Security

- Change `APP_ADMIN_PASS` and both database passwords before the first start
- Use HTTPS via the reverse proxy in production, Moodle sessions and file
  uploads are not safe over plain HTTP
- The database is reachable only on the internal project network
- Regularly update Docker images for security patches
- Backup `./volumes/data/moodledata` and the database together, they must stay
  in sync

## 🔍 Logging

```shell
docker compose --env-file .env logs -f app
```

## 🛠️ Management

```bash
# Start services
docker compose --env-file .env up -d

# Stop services
docker compose --env-file .env down

# Update to latest images
docker compose --env-file .env pull && docker compose --env-file .env up -d

# View logs
docker compose --env-file .env logs -f

# Restart services
docker compose --env-file .env restart
```

## 📋 Requirements

- Docker Engine 20.10+
- Docker Compose V2+
- At least 2 GB of memory, the first boot installs and upgrades Moodle

## 🤝 Author

🤖 casjay: [Github](https://github.com/casjay) 🤖  
🦄 composemgr: [Github](https://github.com/composemgr) 🦄

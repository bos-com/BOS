# BOS Setup Guide

This guide walks you through installing, configuring, and running BOS (Bugema Operating System) on your local machine or server.

---

##  Prerequisites

Before you begin, make sure you have the following installed:

| Tool | Minimum Version | Purpose |
|------|----------------|---------|
| Git | 2.30+ | Cloning the repository |
| Docker | 20.10+ | Containerised deployment (recommended) |
| Docker Compose | 2.0+ | Multi-service orchestration |
| Node.js | 18+ | Frontend development (if running locally) |

---

##  Option A: Docker Setup (Recommended)

This is the fastest way to get BOS running. Docker handles all dependencies automatically.

### Step 1 — Clone the Repository

```bash
git clone https://github.com/bos-com/BOS.git
cd BOS
```

### Step 2 — Configure Environment Variables

```bash
cp .env.example .env
```

Open `.env` in a text editor and update these key values:

```env
# Application
APP_PORT=3000
APP_ENV=development
APP_SECRET=change-this-to-a-random-secret-string

# Database
DB_HOST=db
DB_PORT=5432
DB_NAME=bos_db
DB_USER=bos_user
DB_PASSWORD=change-this-password

# Admin account
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=change-this-admin-password
```

>  **Important:** Always change default passwords before deploying to any server.

### Step 3 — Start BOS

```bash
docker-compose up -d
```

This starts all required services in the background.

### Step 4 — Verify the Installation

```bash
# Check service status
docker-compose ps

# View logs if something seems wrong
docker-compose logs -f
```

### Step 5 — Access BOS

Open your browser and go to: **http://localhost:3000**

Log in with the admin credentials you set in `.env`.

---

##  Option B: Local Development Setup

Use this option if you want to develop or modify BOS without Docker.

### Step 1 — Clone and Enter the Repository

```bash
git clone https://github.com/bos-com/BOS.git
cd BOS
```

### Step 2 — Install Dependencies

```bash
npm install
```

### Step 3 — Configure Environment

```bash
cp .env.example .env
# Edit .env with your local database and app settings
```

### Step 4 — Set Up the Database

Make sure PostgreSQL is running locally, then:

```bash
npm run db:migrate
npm run db:seed   # optional: loads sample data
```

### Step 5 — Start the Development Server

```bash
npm run dev
```

BOS will be available at **http://localhost:3000** with hot-reloading enabled.

---

## ⚙️ Configuration Reference

All configuration is managed through the `.env` file. Here is a full reference:

| Variable | Default | Description |
|----------|---------|-------------|
| `APP_PORT` | `3000` | Port the application listens on |
| `APP_ENV` | `development` | Environment: `development` or `production` |
| `APP_SECRET` | — | Secret key for session encryption (required) |
| `DB_HOST` | `localhost` | Database host |
| `DB_PORT` | `5432` | Database port |
| `DB_NAME` | `bos_db` | Database name |
| `DB_USER` | `bos_user` | Database username |
| `DB_PASSWORD` | — | Database password (required) |
| `ADMIN_EMAIL` | — | Initial admin account email |
| `ADMIN_PASSWORD` | — | Initial admin account password |

---

##  Useful Commands

```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# View live logs
docker-compose logs -f

# Restart a specific service
docker-compose restart web

# Run database migrations
docker-compose exec web npm run db:migrate

# Open a shell in the container
docker-compose exec web sh
```

---

##  Troubleshooting

### Port already in use

```bash
# Find what is using port 3000
sudo lsof -i :3000

# Kill the process or change APP_PORT in your .env
```

### Database connection refused

- Make sure the `db` service is running: `docker-compose ps`
- Check DB credentials in `.env` match `docker-compose.yml`
- Try restarting: `docker-compose restart db`

### Cannot log in to admin panel

- Confirm `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `.env` are set correctly
- Re-run setup: `docker-compose exec web npm run setup`

---

##  Getting Help

If you run into problems not covered here:

1. Check [open issues](https://github.com/bos-com/BOS/issues) — someone may have already reported it
2. Open a [new issue](https://github.com/bos-com/BOS/issues/new) with your OS, Docker version, and the error message
3. Contact the maintainers: kmuwanga@bugemauniv.ac.ug

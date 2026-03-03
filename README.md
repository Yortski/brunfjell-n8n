# n8n Self-Hosted Automation Stack

This package runs:

- n8n (automation platform)
- PostgreSQL database
- Python runner (Selenium, Playwright, OCR support)

Everything runs locally using Docker Desktop.

---

## Requirements

You must have:

- Docker Desktop installed  
  https://www.docker.com/products/docker-desktop/

That’s it.

---

## Quick Start (5 Minutes)

### 1. Download This Folder

Download and extract this project to your computer.

---

### 2. Configure Environment

Duplicate the file: **`.env.example`** and rename it to **`.env`**.

Open **`.env`** and change the password if you want.

---

### 3. Start the Stack

Open a terminal inside this folder and run:

```bash
    docker compose up -d
```

!!! note
  Make sure that Docker desktop is already running with the message **"Docker Running"** or **"Engine Running"**

Wait 10–20 seconds.

---

### 4. Open n8n

Open your browser and go to:

**`http://localhost:5678`**

Done.

---

## What Runs

This stack starts:

- PostgreSQL database
- n8n automation server
- Python runner container for advanced automation

All data is stored locally in Docker volumes.

---

## Updating to New Version

To update to the newest version:

```bash
    docker compose pull
    docker compose up -d
```

---

## Stopping the Stack

```bash
    docker compose down
```

This does NOT delete your data.

---

## Reset Everything (Deletes All Data)

If you want a full reset:

```bash
    docker compose down -v
```

**! This deletes the database and n8n data. !**

---

## Included Docker Images

- brunfjell/n8n-customenvs
- brunfjell/n8n-python-runner
- postgres:15

---

## Important

- Keep your `.env` file **private**.
- **Do not** share your encryption key.
- **Do not** expose this to the internet without SSL.

---

## Support

If something doesn’t work:

1. Make sure Docker Desktop is running
2. Run:

```bash
    docker compose logs
    docker ps
```

3. Restart Docker Desktop if needed

---

**Enjoy your self-hosted automation stack**

## Project Overview

**ArchiveBox** is a self-hosted internet archiving solution written in Python 3.
It accepts URLs and saves them to disk in multiple formats (HTML snapshots, PDF, screenshot, WARC, git, media, article text, etc).
---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python ≥ 3.7 |
| Web framework | Django 3.0.8 |
| Database | SQLite (`data/index.sqlite3`) |
| Node.js tools | SingleFile, mercury-parser, readability-extractor |
| Packaging | pip / setuptools + npm |
| Containerisation | Docker / docker-compose |
| Type checking | mypy |
| Linting | flake8 |
| Testing | pytest |

---

## Repository Layout

```
archivebox/          # Main Python package
  cli/               # CLI entry points (add, remove, update, list, init, …)
  config/            # All configuration constants and env-var parsing
  core/              # Django app: models, views, admin, forms, migrations
    admin.py         # Django admin configuration
    forms.py         # Django forms
    models.py        # Core ORM models (Snapshot, etc.)
    migrations/      # Django DB migrations
  extractors/        # Individual archiving backends (wget, chrome, git, …)
  index/             # Index read/write helpers (SQL, JSON, HTML)
    schema.py        # Link dataclass (the canonical in-memory snapshot type)
    sql.py           # SQLite index helpers
  parsers/           # Input parsers (RSS, Pocket, browser history, plain URL, …)
  themes/            # Django templates and static assets
  main.py            # Top-level library API (add, remove, update, list, …)
  manage.py          # Django management entry point
  util.py            # Shared utility functions
  system.py          # OS-level helpers (cron, dir size, …)
tests/               # pytest test suite
bin/                 # Shell helper scripts
docs/                # Documentation sources
Dockerfile           # Docker image definition
docker-compose.yml   # Compose stack
setup.py             # Python package metadata (reads version from package.json)
Pipfile              # Pipenv dev environment
```


## Development Setup

```bash
# 1. Clone
git clone
cd ArchiveBox

# 2. Install Python dependencies (editable)
pip install -e ".[dev]"

# 3. Install Node.js dependencies
npm install

# 4. Initialise a local data directory
mkdir -p /tmp/archivebox-data
archivebox init --setup   # run inside the data dir, or set OUTPUT_DIR

# 5. Create a Django superuser (for the web UI)
archivebox manage createsuperuser

# 6. Start the development server
archivebox server 0.0.0.0:8000
```

---

## Running Tests

```bash
# Run all tests
pytest tests/

# Run a specific test file
pytest tests/test_add.py -v

# Run with output
pytest tests/ -s
```

---

## Common Commands

```bash
archivebox init              # Initialise a new archive directory
archivebox add <URL>         # Archive a URL
archivebox add < urls.txt    # Archive a list of URLs from stdin
archivebox remove <URL>      # Remove a snapshot
archivebox update            # Re-run extractors on existing snapshots
archivebox list              # List all archived URLs
archivebox config            # Show / set configuration
archivebox server            # Start the web UI
archivebox manage <cmd>      # Run Django management commands
```

---

## Docker

```bash
# Start the full stack
docker-compose up -d

# Add a URL
docker-compose run archivebox add 'https://example.com'

# Open the web UI
open http://127.0.0.1:8000/admin/
```

---

# OSPA — Prosopographical Data Collection System

A Flask + React + Neo4j platform for biographical data collection, duplicate detection, and social-network analysis of historical figures.

Distributed as a ready-to-run Docker image. **Source code is not public.**

---

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Quick Start](#quick-start)
- [First-Time Setup: Create the Admin User](#first-time-setup-create-the-admin-user)
- [Using the System](#using-the-system)
  - [Login](#login)
  - [Dashboard](#dashboard)
  - [Persons](#persons)
  - [Writers](#writers)
  - [Duplicates](#duplicates)
  - [Analytics](#analytics)
  - [R Analytics](#r-analytics)
  - [Compare](#compare)
  - [Admin Panel](#admin-panel)
- [Data Backup](#data-backup)
- [Upgrading](#upgrading)
- [Troubleshooting](#troubleshooting)
- [Acknowledgement](#acknowledgement)
- [License](#license)
- [Contact](#contact)

---

## Features

- **Biography collection** — upload, parse, and annotate biographical sources
- **Person / Writer entities** — track who wrote about whom, with full provenance
- **Duplicate detection** — fuzzy matching + BERT embeddings to find and merge duplicate persons
- **Network analysis** — interactive 2D/3D force-directed graphs of relationships
- **Analytics dashboard** — completion stats, upload activity, word clouds, Sankey diagrams
- **R-powered analytics** — advanced statistical analysis via embedded R runtime
- **Admin panel** — user management, role assignments, backup/restore, work tracking
- **Multi-user** — role-based access control (admin, editor, viewer)
- **Export** — CSV, Excel, JSON, full Neo4j dump

---

## Requirements

- **Docker** ≥ 20.10 and **Docker Compose** ≥ 2.0
- **~2 GB** disk space (image + database)
- **4 GB RAM** recommended
- **Apple Silicon (M1/M2/M3) Macs:** the image runs under Rosetta emulation (`platform: linux/amd64` is set in the compose file)

---

## Quick Start

### 1. Create a working directory and download the compose file

```bash
mkdir ospa && cd ospa
curl -O https://raw.githubusercontent.com/iytedbb/ospa-prosopographical-network-docker/main/docker-compose.yml
curl -O https://raw.githubusercontent.com/iytedbb/ospa-prosopographical-network-docker/main/.env.example
```

### 2. Create your `.env` file

```bash
cp .env.example .env
```

Open `.env` and set:
- `NEO4J_PASSWORD` → a strong password for the Neo4j database
- `FLASK_SECRET_KEY` → a random 32+ character string

Generate a good secret key:
```bash
python3 -c "import secrets; print(secrets.token_urlsafe(32))"
```

### 3. Pull and start the containers

```bash
docker compose pull
docker compose up -d
```

Wait ~30 seconds for Neo4j to become healthy, then verify:

```bash
curl http://localhost:5001/api/health
# → {"status": "ok"}
```

Open **http://localhost:5001** in your browser. You'll see the login page, but no users exist yet — continue below.

---

## First-Time Setup: Create the Admin User

The system ships with **no users**. Create the first admin from inside the running container:

```bash
docker compose exec web python scripts/create_admin.py
```

You'll be prompted for:
- **Admin username** (3–32 characters, letters/digits/`._-`)
- **Password** (entered twice)

Once created, log in at **http://localhost:5001** with those credentials.

---

## Using the System

### Login

Visit **http://localhost:5001**. Enter the admin credentials you created above.

### Dashboard

The home page (`/`) shows:
- Total counts: writers, persons, mentions, uploaded files
- Completion status breakdown (incomplete, in-progress, complete)
- Recent upload activity

### Persons

**`/persons`** — browse, search, and edit biographical subjects.

Each person card shows:
- Normalized name and aliases
- Birth/death dates, places, occupations
- All biographical mentions (which writer mentioned them, in which source, on which page)
- Priority score (auto-calculated based on completeness and mention count)
- Completion status

**Person detail page** actions:
- **Edit** fields inline
- **Split** — if a person record actually represents two different people, split it
- **Merge** — merge with another person record
- **Context preview** — see the original biographical paragraph

### Writers

**`/writers`** — the authors/sources of biographical texts.

Each writer has:
- Name, date range, affiliation
- All persons they mentioned (with source file and page)
- Network of co-mentioned persons

### Duplicates

**`/duplicates`** — detect and merge duplicate person records.

Three detection modes:
- **Fuzzy matching** — name similarity via Levenshtein distance
- **BERT embeddings** — semantic similarity of biographical paragraphs
- **Manual selection** — pick candidates yourself

Each duplicate pair shows both records side-by-side with a **Merge** / **Keep separate** / **Split** action.

### Analytics

**`/analytics`** — interactive visualizations:

- **2D / 3D force-directed network graph** — zoom, pan, click nodes to see details
- **Sankey diagram** — flow of mentions from writers → persons → sources
- **Word cloud** — most common terms in biographical texts
- **Timeline** — mentions and activity over time
- **Completion heatmap** — which fields are most/least filled

### R Analytics

**`/r-analytics`** — advanced statistics powered by R:

- Centrality measures (degree, betweenness, closeness, PageRank)
- Community detection (Louvain, Leiden)
- Network density, modularity, diameter
- Exportable report (PDF)

### Compare

**`/compare`** — side-by-side comparison of any two persons or writers.

### Admin Panel

**`/admin`** — only visible to users with `admin` role.

Sections:

#### User Management
- **Create user** — username, password, role (admin / editor / viewer)
- **List users** — see all users with role, last login, active status
- **Reset password** — generates a random 10-character password, shown once
- **Delete user**
- **Change role**

#### Backup & Restore
- **Create backup** — dumps entire Neo4j database to a file in `./backups/`
- **List backups** — see all saved backups with timestamp and size
- **Restore backup** — replaces current database with selected backup
- **Download backup** — save `.dump` file to your computer

#### Work Tracking
- **Activity log** — every person edit, merge, split by user and time
- **Work stats** — per-user edit counts, time spent
- **Recalculate priorities** — re-run the priority score algorithm over all persons (use after bulk imports)

#### System Info
- Neo4j version and status
- Index status (Person, Writer, Mention, User indexes)
- Current session count

---

## Data Backup

Your data lives in two places:

| What | Where |
|---|---|
| Neo4j database | Docker volume `neo4j_data` |
| Uploaded source files | `./data/` (bind-mounted) |
| Backups (`.dump` files) | `./backups/` (bind-mounted) |

### Automatic backup strategy

Create backups from the Admin Panel → **Backup & Restore** → **Create backup**. The `.dump` file appears in `./backups/`.

### Manual backup (command line)

```bash
docker compose exec db neo4j-admin database dump neo4j --to-path=/data
docker cp $(docker compose ps -q db):/data/neo4j.dump ./backups/manual-$(date +%Y%m%d).dump
```

### Restore from backup

Use the Admin Panel → **Backup & Restore** → select file → **Restore**.

---

## Upgrading

To pull the latest version:

```bash
docker compose pull
docker compose up -d
```

Your data persists across upgrades (stored in the `neo4j_data` volume and `./data/` directory).

**Tip:** create a backup before upgrading.

---

## Troubleshooting

### Login page shows but won't accept my credentials

Did you create the admin user? See [First-Time Setup](#first-time-setup-create-the-admin-user).

### "platform mismatch" error on Apple Silicon

The compose file sets `platform: linux/amd64`. If you removed it, put it back — the image is amd64-only.

### Neo4j won't start

```bash
docker compose logs db
```

Common causes:
- `NEO4J_PASSWORD` is missing from `.env` or too short (must be ≥ 8 chars)
- Port 7474 or 7687 already in use — change ports in `docker-compose.yml`
- Corrupted volume: `docker compose down -v` (⚠️ destroys data)

### Web container healthy but page is blank / white screen

Hard-refresh your browser (`Cmd+Shift+R` on Mac, `Ctrl+Shift+R` on Linux/Windows) to bypass the asset cache.

### How do I see live logs?

```bash
docker compose logs -f web
docker compose logs -f db
```

### Reset everything and start from scratch

```bash
docker compose down -v   # ⚠️ deletes all data
rm -rf data backups
docker compose up -d
docker compose exec web python scripts/create_admin.py
```

---

## Acknowledgement

This study was supported by the Scientific and Technological Research Council of Turkey (TÜBİTAK) under the Grant Number **323K372**. The authors thank TÜBİTAK for their support.

---

## License

The Docker image (`iytedbb/ospa-biography`) is provided free of charge for academic and non-commercial research use. The source code is **not public**.

For commercial use or custom deployments, contact the maintainer.

---

## Contact

- **Docker Hub:** https://hub.docker.com/r/iytedbb/ospa-biography
- **Issues:** open an issue in this repository for bug reports or installation help

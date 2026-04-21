# OSPA — Prosopographical Data Collection & Network Analysis System

A digital humanities platform for the collection, curation, and network analysis of prosopographical data — the study of groups of historical figures through their shared attributes, relationships, and biographical traces.

Built on Flask + React + Neo4j, distributed as a ready-to-run Docker image. **Source code is not public.**

---

## Table of Contents

- [What is Prosopography?](#what-is-prosopography)
- [Why OSPA?](#why-ospa)
- [Research Applications](#research-applications)
- [Features](#features)
- [Requirements](#requirements)
- [Quick Start](#quick-start)
- [First-Time Setup: Create the Admin User](#first-time-setup-create-the-admin-user)
- [Using the System](#using-the-system)
- [Data Backup](#data-backup)
- [Upgrading](#upgrading)
- [Troubleshooting](#troubleshooting)
- [Citation](#citation)
- [Acknowledgement](#acknowledgement)
- [License](#license)
- [Contact](#contact)

---

## What is Prosopography?

**Prosopography** is the historical investigation of the common characteristics of a group of people whose individual biographies may be largely untraceable. Rather than studying a few well-documented figures, prosopographers reconstruct collective portraits of classes, professions, institutions, or scholarly networks by systematically gathering scattered biographical fragments — names mentioned in letters, chronicles, registers, dictionaries, manuscripts — and connecting them.

In the digital age, prosopography intersects directly with **social network analysis**, **graph databases**, and **computational history**. A single biographical mention is a tiny data point. Thousands of them, properly linked, reveal the hidden architecture of an intellectual tradition, a diaspora, a court, a scientific community, or a literary circle.

OSPA is designed for this scale.

---

## Why OSPA?

Most historians working with prosopographical sources end up with:
- Excel spreadsheets that lose relational structure
- Word documents with free-text notes
- Personal databases that can't be shared, queried, or visualized
- Duplicate entries across sources with no systematic way to resolve them

OSPA provides:

- **A graph-native data model** — persons, writers, mentions, and sources are all first-class entities in a Neo4j graph, preserving every relationship
- **Source-level provenance** — every biographical claim is traceable back to the exact writer, source file, and page number
- **Fuzzy + semantic duplicate detection** — uses both Levenshtein string similarity and BERT multilingual embeddings to surface potential duplicates across variant spellings and transliterations
- **Interactive network visualization** — 2D and 3D force-directed graphs that let researchers explore the social topology of their corpus
- **R-powered analytics** — centrality, community detection, modularity, and other SNA measures baked in
- **Collaborative curation** — multi-user with role-based access and full activity tracking
- **Exportable** — every view and dataset can be exported as CSV, Excel, JSON, or a full Neo4j dump for further analysis in Gephi, Cytoscape, or custom pipelines

---

## Research Applications

OSPA is suited to a wide range of digital humanities inquiries:

### Intellectual History & History of Science
- Reconstruct teacher–student chains across centuries
- Map the diffusion of ideas, books, or manuscripts through scholarly networks
- Identify hubs, brokers, and peripheral figures in knowledge communities

### Literary Studies
- Trace citation and reference networks across literary corpora (diwans, tezkires, biographical dictionaries)
- Analyze patronage relationships between poets and patrons
- Map geographic and chronological distribution of literary production

### Religious & Hagiographic Studies
- Build networks of transmitters (isnad analysis in Islamic hadith studies, spiritual genealogies in Sufi tariqas, apostolic succession in Christian traditions)
- Detect regional schools and doctrinal lineages

### Migration & Diaspora Studies
- Track movement of individuals and communities through biographical mentions
- Reconstruct exile networks, diplomatic circles, merchant diasporas

### Institutional History
- Map personnel flows through courts, universities, monasteries, academies
- Identify career trajectories and institutional affiliations over time

### Comparative Biography
- Cluster individuals by shared attributes (birthplace, occupation, period)
- Compare subgroups quantitatively (e.g., 16th-century Ottoman scholars vs. 17th-century ones)

### Methodological Research
- Evaluate different name-matching and record-linkage algorithms on historical corpora
- Study data quality and completeness patterns in historical sources

---

## Features

- **Biography collection** — upload biographical sources (Excel, plain text), parse entries, annotate with structured fields
- **Person & Writer entities** — distinguish authors (writers) from subjects (persons), with full bidirectional mention graph
- **Source provenance** — every mention records source file, page, and original paragraph context
- **Duplicate detection & resolution**
  - Levenshtein-based fuzzy name matching with configurable thresholds
  - BERT multilingual sentence embeddings for semantic similarity
  - Side-by-side merge interface with manual override
  - Split tool for records that conflate multiple individuals
- **Network visualization**
  - 2D force-directed graph (react-force-graph-2d)
  - 3D interactive graph (react-force-graph-3d)
  - Configurable node/edge filters
- **Analytics dashboard**
  - Completion statistics (which biographical fields are filled for which subgroups)
  - Sankey diagrams (flows between writers, persons, sources)
  - Word clouds over biographical text
  - Timeline of mentions and uploads
- **R-powered network analytics**
  - Degree, betweenness, closeness, eigenvector, PageRank centrality
  - Louvain and Leiden community detection
  - Density, modularity, diameter, average path length
  - PDF report export
- **Admin panel**
  - User management with role-based access (admin / editor / viewer)
  - Automatic and manual backup/restore of Neo4j database
  - Per-user work tracking and activity audit log
  - System-wide priority recalculation
- **Export** — CSV, Excel, JSON, full Neo4j `.dump`
- **Multilingual** — interface works with Turkish, Arabic, Persian, English source material; BERT embeddings are multilingual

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
- `NEO4J_PASSWORD` → a strong password for the Neo4j database (≥ 8 characters)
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

Open **http://localhost:5001** in your browser.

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

### Dashboard (`/`)
- Total counts: writers, persons, mentions, uploaded files
- Completion status breakdown (incomplete, in-progress, complete)
- Recent upload activity

### Persons (`/persons`)
Browse, search, and edit biographical subjects. Each person card shows normalized name, aliases, dates, places, occupations, all mentions with source/page, priority score, and completion status.

**Person detail actions:**
- **Edit** fields inline
- **Split** — if a person record actually represents two different historical figures
- **Merge** — unify with another person record
- **Context preview** — jump to the original biographical paragraph in the source

### Writers (`/writers`)
The authors/sources of biographical texts. Each writer has a biographical profile plus a network of all persons they mentioned, with source and page metadata.

### Duplicates (`/duplicates`)
Three detection modes:
- **Fuzzy matching** — name similarity via Levenshtein distance with configurable threshold
- **BERT embeddings** — semantic similarity of biographical paragraphs using multilingual transformer
- **Manual selection**

Each candidate pair shows both records side-by-side with **Merge** / **Keep separate** / **Split** actions.

### Analytics (`/analytics`)
- **2D / 3D force-directed network graph** — zoom, pan, click nodes
- **Sankey diagram** — flow of mentions across entity types
- **Word cloud** — most common terms in biographical texts
- **Timeline** — mentions and activity over time
- **Completion heatmap** — field-level data density

### R Analytics (`/r-analytics`)
Advanced statistical analysis powered by an embedded R runtime:
- Centrality measures (degree, betweenness, closeness, eigenvector, PageRank)
- Community detection (Louvain, Leiden)
- Network density, modularity, diameter, average path length
- Exportable PDF report

### Compare (`/compare`)
Side-by-side comparison of any two persons or writers, with difference highlighting.

### Admin Panel (`/admin`)
Only visible to users with `admin` role.

**User Management**
- Create user (username, password, role: admin / editor / viewer)
- List users with role, last login, active status
- Reset password (generates random 10-char password, shown once)
- Delete user, change role

**Backup & Restore**
- Create backup → `.dump` file in `./backups/`
- List, download, and restore backups from the UI
- Restore replaces the current database

**Work Tracking**
- Activity log — every edit, merge, split with user and timestamp
- Per-user statistics — edit counts, time spent
- Recalculate priorities — re-run priority scoring after bulk imports

**System Info**
- Neo4j version and health
- Index status
- Active session count

---

## Data Backup

Your data lives in three locations:

| What | Where |
|---|---|
| Neo4j database | Docker volume `neo4j_data` |
| Uploaded source files | `./data/` (bind-mounted) |
| Backup `.dump` files | `./backups/` (bind-mounted) |

### From the UI
Admin Panel → **Backup & Restore** → **Create backup**. The file appears in `./backups/`.

### From the command line
```bash
docker compose exec db neo4j-admin database dump neo4j --to-path=/data
docker cp $(docker compose ps -q db):/data/neo4j.dump ./backups/manual-$(date +%Y%m%d).dump
```

### Restore
Use the Admin Panel → **Backup & Restore** → select file → **Restore**.

---

## Upgrading

```bash
docker compose pull
docker compose up -d
```

Data persists across upgrades. **Always create a backup before upgrading.**

---

## Troubleshooting

### Login page shows but won't accept my credentials
You haven't created the admin user yet — see [First-Time Setup](#first-time-setup-create-the-admin-user).

### "platform mismatch" error on Apple Silicon
The compose file sets `platform: linux/amd64`. If you removed it, put it back — the image is amd64-only (runs under Rosetta emulation).

### Neo4j won't start
```bash
docker compose logs db
```
Common causes:
- `NEO4J_PASSWORD` missing or too short (< 8 characters)
- Port 7474 or 7687 already in use — change ports in `docker-compose.yml`
- Corrupted volume: `docker compose down -v` (⚠️ destroys data)

### Web container healthy but page is blank
Hard-refresh to bypass the asset cache: `Cmd+Shift+R` (Mac) or `Ctrl+Shift+R` (Linux/Windows).

### Live logs
```bash
docker compose logs -f web
docker compose logs -f db
```

### Reset everything
```bash
docker compose down -v   # ⚠️ deletes all data
rm -rf data backups
docker compose up -d
docker compose exec web python scripts/create_admin.py
```

---

## Citation

If you use OSPA in academic work, please cite:

### APA
> İlter, M. (2026). *OSPA: Prosopographical Data Collection & Network Analysis System* (Version 1.0.1) [Computer software]. Izmir Institute of Technology. https://github.com/iytedbb/ospa-prosopographical-network-docker

### BibTeX
```bibtex
@software{ilter2026ospa,
  author       = {İlter, Mustafa},
  title        = {{OSPA}: Prosopographical Data Collection \& Network Analysis System},
  year         = {2026},
  version      = {1.0.1},
  institution  = {Izmir Institute of Technology},
  url          = {https://github.com/iytedbb/ospa-prosopographical-network-docker},
  note         = {Supported by TÜBİTAK Grant No. 323K372}
}
```

---

## Acknowledgement

This study was supported by the Scientific and Technological Research Council of Turkey (TÜBİTAK) under the Grant Number **323K372**. The authors thank TÜBİTAK for their support.

---

## License

The Docker image (`iytedbb/ospa-biography`) is provided free of charge for academic and non-commercial research use. The source code is **not public**.

For commercial use or custom deployments, please contact the maintainer.

---

## Contact

- **Maintainer:** Mustafa İlter, Izmir Institute of Technology
- **Docker Hub:** https://hub.docker.com/r/iytedbb/ospa-biography
- **Issues:** open an issue in this repository for bug reports or installation help

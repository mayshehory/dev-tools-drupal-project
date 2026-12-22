# Drupal Deployment & Backup Automation

**A containerized Drupal website with a PostgreSQL database, automated using Docker and Bash.**

This team project was developed for a Development Tools course. The website contains a glossary of Linux commands and demonstrates a reproducible workflow for provisioning infrastructure, backing up application data and restoring a site.

## Infrastructure

```mermaid
flowchart LR
    A[Browser] -->|Port 8080| B[Drupal container]
    B -->|Docker network| C[PostgreSQL container]
    B --> D[(Drupal volume)]
    C --> E[(Database volume)]
    D --> F[File backup]
    E --> G[SQL backup]
```

## What the project demonstrates

- Docker containers, an isolated project network and persistent named volumes.
- Bash automation for environment setup and teardown.
- PostgreSQL database export with `pg_dump` and import with `psql`.
- Drupal file-volume backup and restoration using compressed archives.
- Environment portability through shared scripts and backups.

## Automation scripts

| Script | Purpose |
| --- | --- |
| [setup.sh](setup.sh) | Creates or starts the network, volumes and containers |
| [backup.sh](backup.sh) | Exports the database and archives Drupal files |
| [restore.sh](restore.sh) | Restores the database and Drupal file volume |
| [cleanup.sh](cleanup.sh) | Removes project containers, volumes, network and associated images |

The `backup/` directory contains the database and website files used for restoration.

## Local demonstration

**Use a dedicated local test environment only.** The course scripts use fixed container names, demo credentials, published ports and unpinned Docker image tags. Review the scripts and backups before running them; the project is not configured for production hosting.

Prerequisites: Linux or a compatible Bash environment, Docker, and access to the Docker daemon.

```bash
chmod +x *.sh
./setup.sh
```

Wait for the database to finish starting, then restore the course site in the disposable environment:

```bash
./restore.sh
```

Open `http://localhost:8080` to view the restored Linux command glossary. The restore process overwrites the targeted database and Drupal volume.

To create a backup:

```bash
./backup.sh
```

To tear down the disposable environment, review `cleanup.sh` first. It removes project data volumes and associated Docker images.

## Technology stack

Ubuntu / Linux, Bash, Docker, Drupal, PostgreSQL, Git.

## Team members

- May Shehory
- Nir Dor
- Tommer Elankri

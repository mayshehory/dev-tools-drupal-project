# Dev Tools - Drupal Project

## Team Members
- May Shehory
- Nir Dor
- Tomer Elankry

## About the Project

For this project we created a Drupal website running with Docker and PostgreSQL.

The website contains a glossary with Linux commands from the Dev Tools course.  
We also wrote several Bash scripts for setting up the project, backing it up, restoring it and cleaning the environment.

We used Ubuntu, Docker, Drupal, PostgreSQL, Bash and Git.

## Project Files

- `setup.sh` - sets up the Docker network, volumes and containers.
- `backup.sh` - creates a backup of the PostgreSQL database and Drupal files.
- `restore.sh` - restores the website from the backup files.
- `cleanup.sh` - removes the containers, volumes, images and Docker network.
- `backup/` - contains the database and Drupal files backups.

## How to Run

First clone the repository:

```bash
git clone https://github.com/mayshehory/dev-tools-drupal-project.git
cd dev-tools-drupal-project
```

Give the scripts permission to run:

```bash
chmod +x *.sh
```

Run the setup script:

```bash
./setup.sh
```

Then restore the website:

```bash
./restore.sh
```

Open the website at:

```text
http://localhost:8080
```

If the website was already open before running the restore script, refresh the page.

The restored website should contain the users and the course glossary content.

## Backup

After making changes to the website, a new backup can be created with:

```bash
./backup.sh
```

The backup files are saved in the `backup` folder.

## Cleanup

To remove the Docker environment:

```bash
./cleanup.sh
```

This removes the containers, volumes, images and network created for the project.

## Notes

Docker needs to be installed before running the scripts.

On the first setup, Docker may take some time to download the required images.

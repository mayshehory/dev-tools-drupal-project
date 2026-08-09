# Dev Tools - Drupal Project

## Team Members
- May Shehory
- Nir Dor
- Tommer Elankri

## About the Project

For this project we created a Drupal website running with Docker and PostgreSQL.

The website contains a glossary with Linux commands from the Dev Tools course.  
We also wrote several Bash scripts for setting up the project, backing it up, restoring it and cleaning the environment.

We used Ubuntu, Docker, Drupal, PostgreSQL, Bash and Git.

## What We Were Required to Do

The assignment required us to:

- Set up a Drupal website together with a database, all running inside Docker containers.
- Create a dedicated Docker network so the containers can communicate with each other.
- Install a PostgreSQL database container using the latest image, exposing its default port (5432) with the required root password.
- Install the Drupal container and expose it on port 8080, mapped to port 80 inside the container.
- Configure Drupal through the browser: set the interface language, connect it to the database using the database container name, set the site name to include all team members, create the `demoadmin` administrator account, create a user account for each team member, and add glossary content from the course.
- Write scripts that automate the whole process: `setup.sh`, `backup.sh`, `restore.sh` and `cleanup.sh`.
- Back up the database and the Drupal files, restore them on another Linux machine, and finally clean the environment.
- Store the backup files, the scripts and this README in a shared Git repository.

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

Log in as the administrator to verify the restore succeeded:

- Click the **Log in** link.
- Username: `demoadmin`
- Password: `secretpass`

After logging in you should see the admin username at the top of the page and the glossary of Linux commands on the home page.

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

---
title: "Deploying the Video Game API with Docker"
description: "How to build and run the API using Docker, NGINX, PHP, and MySQL"
draft: false
---

My Video Game REST API runs using three Docker containers. The setup script builds and starts the application without having to manually configure each service.

## The Three Containers

```
Browser :8000 -> nginx :80 -> php :9000 -> mysql :3306
```

| Service | Role |
|---|---|
| nginx | Web server that forwards PHP requests |
| php | Runs the Laravel application using PHP-FPM |
| mysql | Stores the video game and user data |

## Requirements

- Docker Desktop
- Docker Compose
- WSL2 for Windows
- Python 3 for the automated test script

## Start the Application

From the Project 2 folder:

```bash
cd code
bash setup.sh
```

## What setup.sh Does

1. Copies env.example to .env if needed.
2. Builds the Docker images.
3. Creates the Laravel application if it does not exist.
4. Copies the project files from api-src into Laravel.
5. Installs Composer dependencies, including Sanctum.
6. Configures the MySQL connection and application key.
7. Sets permissions for Laravel storage and cache folders.
8. Starts the three containers and waits for them.
9. Runs migrations and seeders.
10. Displays the container status and application URLs.

The script stops if a command fails.

## Check the Containers

```bash
docker compose ps
```

During testing, all three containers showed a healthy status.

## Test the API

```bash
bash test_curl.sh
```

All 18 automated API tests passed.

The API is available at:

http://localhost:8000/api/games

The browser test client is available at:

http://localhost:8000/test_client.html

## Stop the Application

```bash
docker compose down
```

This stops the containers while keeping the database volume.

## Common Problems

| Problem | Solution |
|---|---|
| Permission denied | Check ownership of the Laravel files |
| Database connection error | Check the MySQL settings and container status |
| Port 8000 already in use | Stop the conflicting service |
| 502 Bad Gateway | Check the PHP container and its logs |
| Unauthorized request | Log in and use a valid Bearer token |

Container logs can help identify deployment problems.

## Tools Used

- Laravel 13.46.0
- MySQL 8.0
- Docker 29.10.1
- Docker Compose 5.8.1
- NGINX
- Laravel Sanctum

## GitHub Pages

Hugo is used to build the documentation website. GitHub Actions builds and publishes the website when changes are pushed to the GitHub Pages repository.

GitHub Pages hosts the documentation, not the running Laravel API.

## References

- ASE 230 Module 3: Docker deployment course materials.
- ASE 230 Module 3: Hugo my-portfolio layouts, CSS, and archetypes.
- ASE 230 Module 3: GitHub Pages Hugo deployment workflow.
- ASE 230 Project 2 documentation template.

## Deployment Screenshots

### Running Docker Containers

![All three Docker containers running and healthy](/images/docker-containers.png)

### Database Seeding and API Response

![Successful database seeding and API response](/images/api-tests.png)

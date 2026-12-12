---
title: "Deployment"
draft: false
---

## Local Deployment

The API runs in three Docker containers:

- NGINX web server
- PHP-FPM running Laravel
- MySQL database

Docker Compose manages the containers and their network.

Start the containers:

    docker compose up -d --build

Check the containers:

    docker compose ps

Run the API tests:

    bash test_curl.sh

The local API is available at http://localhost:8000/api/games.

Stop the containers:

    docker compose down

## Website Deployment

The documentation website uses Hugo and GitHub Pages.
GitHub Actions builds and publishes the website whenever
changes are pushed to the repository.

GitHub Pages hosts the documentation, while the Laravel
API runs locally using Docker.


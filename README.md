# inet4031-testlab12

## Project Overview
This lab containerizes a three-tier IT ticket management application using Docker and Docker Compose. The application consists of three services: Apache (reverse proxy), Flask (Python web API), and MariaDB (relational database). Each service runs in its own container and they communicate over a shared Docker network.

## Prerequisites
- Ubuntu 24.04 Server VM
- Docker 29.x installed
- Docker Compose v2 installed
- Port 80 available (stop any existing Apache with `sudo systemctl stop apache2`)

## Getting Started
Clone the repository and navigate into it:

git clone https://github.com/Programming-Mellow/inet4031-testlab12.git
cd inet4031-testlab12

Copy the environment file and fill in your credentials:

cp .env.example .env
nano .env

Build and start the stack:

docker compose up --build

## Configuration
Environment variables are stored in .env (never committed to version control):
- DB_ROOT_PASSWORD - MariaDB root password
- DB_NAME - Database name (ticketdb)
- DB_USER - Flask database user
- DB_PASSWORD - Flask database user password

## Verification
Check container health:

docker compose ps

Test the health endpoint:

curl http://localhost:80/health

Run the check script:

chmod +x check-lab.sh
./check-lab.sh

All 9 checks should pass.

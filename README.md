# Dockerized Employee Management API

## Project Overview

This project demonstrates containerization of a .NET 8 Employee Management CRUD API using Docker. The application has been optimized using multi-stage builds, Docker networking, volumes, security best practices, and Docker Compose for multi-container deployment.

The project was created as part of a Docker Advanced Assignment and covers Docker image optimization, networking, persistent storage, security hardening, and vulnerability scanning.

---

## Technologies Used

* .NET 8 Web API
* Docker
* Docker Compose
* SQL Server Container
* Trivy Vulnerability Scanner
* GitHub

---

## Project Structure

```text
DockerTrainingMay26App/
│
├── Controllers/
├── Models/
├── Services/
├── Properties/
│
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .env
├── README.md
│
└── logs/
```

---

## Features

* Employee CRUD Operations
* Dockerized Application
* Multi-Stage Docker Build
* Custom Docker Network
* Named Docker Volumes
* Bind Mounts
* Docker Compose Deployment
* Volume Backup & Restore
* Vulnerability Scanning
* Secret Management
* Least Privilege Configuration

---

# Dockerfile Optimization

The Dockerfile was optimized using multi-stage builds to reduce image size and improve build performance.

### Optimized Dockerfile

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build

WORKDIR /src

COPY *.csproj .
RUN dotnet restore

COPY . .

RUN dotnet publish -c Release -o /app/publish

FROM mcr.microsoft.com/dotnet/aspnet:8.0

WORKDIR /app

COPY --from=build /app/publish .

USER 1001

EXPOSE 80

ENTRYPOINT ["dotnet", "DockerTrainingMay26App.dll"]
```

---

# Docker Ignore

The following files and folders are excluded from Docker builds:

```text
bin/
obj/
.vs/
.git/
README.md
```

---

# Build Docker Image

```bash
docker build -t employee-api .
```

Verify image:

```bash
docker images
```

---

# Run Container

```bash
docker run -d -p 8080:80 --name employee-api employee-api
```

Verify:

```bash
docker ps
```

---

# Docker Compose Configuration

```yaml
version: '3.8'

services:

  api:
    build: .
    container_name: employee-api

    ports:
      - "8080:80"

    volumes:
      - ./logs:/app/logs

    networks:
      - employee-network

    read_only: true

  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest

    container_name: sqlserver

    environment:
      SA_PASSWORD: ${SA_PASSWORD}
      ACCEPT_EULA: "Y"

    ports:
      - "1433:1433"

    volumes:
      - sql_data:/var/opt/mssql

    networks:
      - employee-network

networks:
  employee-network:

volumes:
  sql_data:
```

---

# Environment Variables

Create a `.env` file:

```text
SA_PASSWORD=YourStrong!Passw0rd
```

This prevents sensitive information from being hardcoded in source files.

---

# Docker Network

Create custom network:

```bash
docker network create employee-network
```

List networks:

```bash
docker network ls
```

Inspect network:

```bash
docker network inspect employee-network
```

---

# Docker Volumes

Create volume:

```bash
docker volume create sql_data
```

List volumes:

```bash
docker volume ls
```

Inspect volume:

```bash
docker volume inspect sql_data
```

---

# Bind Mount Demonstration

The following bind mount is configured:

```yaml
volumes:
  - ./logs:/app/logs
```

Purpose:

* Share files between host and container
* Persist application logs
* Simplify troubleshooting

---

# Volume Backup

```bash
docker run --rm -v sql_data:/volume -v <host-path>:/backup ubuntu tar czf /backup/sql_backup.tar.gz /volume
```

This creates a compressed backup of the Docker volume.

---

# Volume Restore

```bash
docker run --rm -v sql_data:/volume -v <host-path>:/backup ubuntu bash -c "cd /volume && tar xzf /backup/sql_backup.tar.gz --strip 1"
```

This restores data from the backup archive.

---

# Security Best Practices

## Non-Root User

The application container runs as a non-root user:

```dockerfile
USER 1001
```

Verification:

```bash
docker inspect employee-api --format="{{.Config.User}}"
```

---

## Secret Management

Sensitive information is stored using environment variables:

```yaml
SA_PASSWORD: ${SA_PASSWORD}
```

instead of hardcoded passwords.

---

## Least Privilege Configuration

Containers are configured using the principle of least privilege:

* Non-root user
* Read-only filesystem
* Restricted resource usage
* Environment-based secrets

Example:

```bash
docker run --memory="512m" --cpus="1" employee-api
```

---

# Vulnerability Scanning

Trivy was used to scan container images for vulnerabilities.

Command:

```bash
docker run --rm aquasec/trivy image mcr.microsoft.com/dotnet/aspnet:8.0
```

The scan identified security vulnerabilities and provided remediation information.

---

# Docker Bench Security

Docker Bench Security was evaluated to audit the Docker environment.

Command:

```bash
docker run --rm -it -v /var/run/docker.sock:/var/run/docker.sock docker/docker-bench-security
```

Note:

Some host-level checks may not be fully supported when using Docker Desktop on Windows.

---

# Useful Docker Commands

## Containers

```bash
docker ps
docker ps -a
docker start employee-api
docker stop employee-api
docker rm employee-api
```

## Images

```bash
docker images
docker rmi employee-api
```

## Logs

```bash
docker logs employee-api
```

## Networks

```bash
docker network ls
docker network inspect employee-network
```

## Volumes

```bash
docker volume ls
docker volume inspect sql_data
```

---

# Running the Application

Build and start services:

```bash
docker compose up --build
```

Stop services:

```bash
docker compose down
```

---

# Accessing the Application

Swagger UI:

```text
http://localhost:8080/swagger
```

API Base URL:

```text
http://localhost:8080
```

---

# Assignment Objectives Completed

* Dockerfile Optimization
* Multi-Stage Build
* Custom Docker Network
* Network Management
* Named Volumes
* Bind Mounts
* Volume Backup & Restore
* User Permissions
* Secret Management
* Least Privilege Configuration
* Vulnerability Scanning
* Docker Security Audit
* Docker Compose Deployment

---

# Author

Neha Sharma

Associate Staff Engineer

Docker Advanced Assignment Submission

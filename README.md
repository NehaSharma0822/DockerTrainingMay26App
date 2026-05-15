# DockerTrainingMay26App 🚀

This project is a simple ASP.NET Core Web API containerized using Docker. It demonstrates Docker concepts such as image creation, containerization, Docker Compose, and local Docker registry usage.

---

## 📌 Project Overview

This is an Employee Management Web API built using:

* ASP.NET Core 8.0
* Docker
* Docker Compose
* Local Docker Registry

It supports basic CRUD operations for Employee data.

---

## 🏗️ Features

* Get all employees
* Get employee by ID
* Add employee
* Update employee
* Delete employee
* Swagger UI support
* Docker containerization
* Docker Compose support
* Local Docker registry push/pull

---

## 📁 Project Structure

DockerTrainingMay26App/
├── Controllers/
│   └── EmployeeController.cs
├── Models/
│   └── Employee.cs
├── Program.cs
├── Dockerfile
├── docker-compose.yml
└── README.md

---

## ⚙️ Prerequisites

* .NET 8 SDK
* Docker Engine
* Docker Compose
* Git

---

## 🚀 How to Run Locally (Without Docker)

dotnet restore

dotnet build

dotnet run

Application will run at:
[http://localhost:5225/swagger](http://localhost:5225/swagger)

---

## 🐳 Docker Setup

### Build Docker Image

docker build -t dockertrainingmay26-app:v1 .

### Run Docker Container

docker run -d -p 8080:80 dockertrainingmay26-app:v1

Access Swagger:
[http://localhost:8080/swagger](http://localhost:8080/swagger)

---

## 🧩 Docker Compose Setup

Run application:

docker compose up --build

Stop application:

docker compose down

---

## 📦 Local Docker Registry Setup

### Start Registry

docker run -d -p 5000:5000 --name registry registry:2

### Tag Image

docker tag dockertrainingmay26-app:v1 localhost:5000/employee-api:v1

### Push Image

docker push localhost:5000/employee-api:v1

### Pull Image

docker pull localhost:5000/employee-api:v1

### Run from Registry

docker run -d -p 8081:80 localhost:5000/employee-api:v1

---

## 🔌 API Endpoints

* GET /api/employee
* GET /api/employee/{id}
* POST /api/employee
* PUT /api/employee/{id}
* DELETE /api/employee/{id}

---

## 🐙 Docker Commands Used

* docker build
* docker run
* docker ps
* docker stop
* docker rm
* docker images
* docker logs
* docker compose up
* docker compose down

---

## 👨‍💻 Author

Neha Sharma

---

## 📌 GitHub Repository

[https://github.com/NehaSharma0822/DockerTrainingMay26App](https://github.com/NehaSharma0822/DockerTrainingMay26App)

---

## 📌 Notes

* ASP.NET Core Web API is containerized using Docker
* Local Docker registry is used for private image storage
* Swagger is enabled for API testing
* Multi-container setup supported using Docker Compose

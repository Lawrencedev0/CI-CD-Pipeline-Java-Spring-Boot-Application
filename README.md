# CI/CD Pipeline Java Spring Boot Application

This project is a sample Java Spring Boot application built to demonstrate a continuous integration and deployment pipeline.

## Features

- Spring Boot 3.3 application
- Maven build configuration
- Unit and integration tests
- Docker image support
- GitHub Actions CI/CD pipeline

## Prerequisites

- Java 17+
- Maven 3.9+
- Docker (optional, for image builds)

## Run the application

```bash
mvn spring-boot:run
```

Then open:

- http://localhost:8080/actuator/health
- http://localhost:8080/api/health

## Build the project

```bash
mvn clean test
mvn clean package
```

## Docker build

```bash
docker build -t ci-cd-spring-boot-app .
```

## CI/CD pipeline

The GitHub Actions workflow in `.github/workflows/ci-cd.yml` runs on push and pull requests, performs the Maven test/build lifecycle, and publishes a Docker image on the main branch.

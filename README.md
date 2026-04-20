# Job Portal

A Spring Boot backend application for managing job postings, companies, and application tracking.

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.5-6db33f?style=flat-square&logo=spring)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-25-538c98?style=flat-square&logo=openjdk&logoColor=white)](https://www.java.com)
[![Maven](https://img.shields.io/badge/Maven-3.9+-C71A?style=flat-square&logo=apache%20maven)](https://maven.apache.org)
[![H2 Database](https://img.shields.io/badge/H2-Database-0064d8?style=flat-square)](https://www.h2database.com)

## Overview

Job Portal is a RESTful API backend built with Spring Boot that provides endpoints for managing job listings and company data. It uses API versioning via MIME type parameters and persists data to a local file-based H2 database.

## Features

- **RESTful API Architecture**: Convention-based endpoints with proper HTTP methods
- **API Versioning**: Supports multiple API versions through Accept header
- **File-based Persistence**: H2 database stored locally in `./data/jobportal`
- **H2 Console**: Web-based database management console
- **Spring Boot DevTools**: Fast development iteration

## Getting Started

### Prerequisites

- Java Development Kit (JDK) 25 or higher
- Maven 3.9+

### Build

```bash
./mvnw clean install
```

### Run

```bash
./mvnw spring-boot:run
```

The application starts on `http://localhost:8080`.

## API Versioning

The API uses MIME type versioning through the `Accept` header. Include the version parameter to request a specific API version:

```http
Accept: application/json;v=1.0
```

### Supported Versions

| Version | Description |
|---------|-------------|
| `1.0` | Default version |
| `2.0` | Version 2.0 |
| `3.0` | Version 3.0 |

> [!TIP]
> Omit the version parameter to use the default version (1.0).

## API Endpoints

### Companies

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/companies` | List all companies |

## Database

### H2 Console

Access the web-based H2 console for database management:

1. Navigate to `http://localhost:8080/h2-console`
2. Configure the connection:
   - **JDBC URL**: `jdbc:h2:file:./data/jobportal`
   - **Username**: `sa`
   - **Password**: (leave empty)

### Data Storage

The database file is stored at `./data/jobportal.mv.db` in the project root.

### Seed Data

The application initializes with sample company data on startup from `src/main/resources/sql/jobportal-data.sql`.

## Project Structure

```
src/
├── main/
│   ├── java/com/rooney/jobportal/
│   │   ├── JobportalApplication.java
│   │   ├── config/web/WebConfig.java
│   │   └── company/controller/CompanyController.java
│   └── resources/
│       ├── application.properties
│       └── sql/
│           ├── jobportal-schema.sql
│           └── jobportal-data.sql
└── test/
    └── java/com/rooney/jobportal/
        └── JobportalApplicationTests.java
```

## Configuration

Application settings are in `src/main/resources/application.properties`:

```properties
spring.application.name=jobportal
spring.datasource.url=jdbc:h2:file:./data/jobportal;AUTO_SERVER=true
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
```

> [!NOTE]
> The database persists to disk between restarts. Delete the `./data` folder to reset the database.
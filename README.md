# Job Portal

A Spring Boot backend application for a job portal platform.

## Overview

Job Portal provides RESTful APIs for managing job postings, candidates, and application tracking. Built with Spring Boot 4.0.5 and Java 25.

## Tech Stack

- **Framework**: Spring Boot 4.0.5
- **Language**: Java 25
- **Database**: H2 (in-memory)
- **Build Tool**: Maven

## Features

- RESTful API architecture
- API versioning via MIME type
- In-memory H2 database
- Spring Boot DevTools for development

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

The API uses MIME type versioning. Include the version in the `Accept` header:

```
Accept: application/json;v=1.0
```

### Supported Versions

- `1.0` (default)
- `2.0`
- `3.0`

## Endpoints

### Companies

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/companies` | List all companies |

## Project Structure

```
src/
├── main/
│   ├── java/com/rooney/jobportal/
│   │   ├── JobportalApplication.java
│   │   ├── config/web/WebConfig.java
│   │   └── company/controller/CompanyController.java
│   └── resources/
│       └── application.properties
└── test/
    └── java/com/rooney/jobportal/
        └── JobportalApplicationTests.java
```

## Configuration

Application configuration is in `src/main/resources/application.properties`:

```properties
spring.application.name=jobportal
```

## Testing with Bruno

Import the Bruno collection from `docs/jobportal/` to test the API endpoints.

## API Documentation

Detailed API documentation is available in `docs/jobportal/`.
# Job Portal

A Spring Boot backend application for a job portal platform. Built with Spring Boot 4.0.5 and Java 25.

## Overview

This project provides a RESTful API backend for a job portal application, enabling job posting, candidate management, and application tracking capabilities.

## Tech Stack

- **Framework**: Spring Boot 4.0.5
- **Language**: Java 25
- **Database**: H2 (in-memory)
- **Build Tool**: Maven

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

## Project Structure

```
src/
├── main/
│   ├── java/com/rooney/jobportal/
│   │   └── JobportalApplication.java
│   └── resources/
│       └── application.properties
└── test/
    └── java/com/rooney/jobportal/
        └── JobportalApplicationTests.java
```

## Configuration

Application properties are defined in `src/main/resources/application.properties`.

## API Documentation

Coming soon.
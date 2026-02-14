# Library Management System

A full-stack Java web application built with Spring Boot and Thymeleaf to manage a library catalog.  
It provides secure admin login and complete CRUD flows for books, authors, categories, and publishers.

## Table of Contents

1. Overview
2. Features
3. Tech Stack
4. Project Structure
5. Getting Started
6. Configuration
7. Authentication
8. Routes and Pages
9. CSV Export
10. Seed Data
11. Author


## Overview

This project is a server-rendered Spring Boot application designed for learning and practical CRUD operations.  
It uses:

- Spring MVC controllers for request handling
- Thymeleaf templates for UI rendering
- Spring Data JPA for persistence
- Spring Security (form login) for access control
- H2 in-memory database for local development

## Features

- Secure admin authentication (`/login`)
- Book management:
  - Add, list, search, view details, update, delete
  - Pagination on books list
- Author management:
  - Add, list, view details, update, delete
  - Pagination on authors list
- Category management:
  - Add, list, view details, update, delete
- Publisher management:
  - Add, list, view details, update, delete
- CSV exports for list data
- Responsive UI with shared layout fragments (`header` and `footer`)

## Tech Stack

- Java 17
- Spring Boot 2.6.4
- Spring Web (MVC)
- Spring Data JPA
- Spring Security
- Thymeleaf + Thymeleaf Spring Security extras
- H2 Database (runtime)
- Maven
- OpenCSV
- iText PDF (dependency present)

## Project Structure

```text
src/
  main/
    java/com/knf/dev/librarymanagementsystem/
      controller/       # MVC controllers
      service/          # Service interfaces and implementations
      repository/       # Spring Data repositories
      entity/           # JPA entities (Book, Author, Category, Publisher, User, Role)
      securityconfig/   # Spring Security configuration
      util/             # Utility mappers
      vo/               # Value objects for export
      Application.java  # Entry point + seed data
    resources/
      templates/        # Thymeleaf templates
      static/css/       # Frontend styles
      application.properties
pom.xml
```

## Getting Started

### Prerequisites

- JDK 17 installed
- Maven installed (`mvn -v` should work)

### Run Locally

1. Clone this repository.
2. Build the project:

```bash
mvn clean install
```

3. Start the application:

```bash
mvn spring-boot:run
```

4. Open the app:

```text
http://localhost:9080
```

## Configuration

Current runtime settings are in `src/main/resources/application.properties`:

```properties
server.port=9080
server.error.whitelabel.enabled=false
```

Notes:

- Database is H2 (auto-configured by Spring Boot through dependency).
- All routes except static assets require authentication.

## Authentication

Default seeded admin account:

- Email: `admin@admin.in`
- Password: `Temp123`

Login page:

- `GET /login`

Logout:

- `GET/POST /logout` (configured via Spring Security matcher)

## Routes and Pages

### Core

- `GET /` -> redirects/serves books listing flow
- `GET /books` -> paginated books list
- `GET /searchBook?keyword=...` -> search books
- `GET /book/{id}` -> book detail
- `GET /add` -> add book form
- `POST /add-book` -> create book
- `GET /update/{id}` -> update book form
- `POST /update-book/{id}` -> update book
- `GET /remove-book/{id}` -> delete book

### Authors

- `GET /authors` -> paginated authors list
- `GET /author/{id}` -> author detail
- `GET /addAuthor` -> add author form
- `POST /add-author` -> create author
- `GET /updateAuthor/{id}` -> update author form
- `POST /update-author/{id}` -> update author
- `GET /remove-author/{id}` -> delete author

### Categories

- `GET /categories` -> categories list
- `GET /category/{id}` -> category detail
- `GET /addCategory` -> add category form
- `POST /add-category` -> create category
- `GET /updateCategory/{id}` -> update category form
- `POST /update-category/{id}` -> update category
- `GET /remove-category/{id}` -> delete category

### Publishers

- `GET /publishers` -> publishers list
- `GET /publisher/{id}` -> publisher detail
- `GET /addPublisher` -> add publisher form
- `POST /add-publisher` -> create publisher
- `GET /updatePublisher/{id}` -> update publisher form
- `POST /update-publisher/{id}` -> update publisher
- `GET /remove-publisher/{id}` -> delete publisher

## CSV Export

CSV export endpoint:

- `GET /export/{fileName}`

Typical file names used by UI links:

- `all-book`
- `all-author`
- `all-category`
- `all-publisher`

## Seed Data

On startup, `Application.java` seeds:

- 3 sample books (with linked author/category/publisher)
- 1 admin user (`admin@admin.in` / `Temp123`) if not already present


## Author 

Ravi Singh
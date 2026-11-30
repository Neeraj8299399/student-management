# Student Management System (Enterprise Java Lab: Experiments 1–9)

A Spring Boot RESTful web application for managing students and their enrolled courses, built progressively across **Enterprise Java Lab Experiments 1–9**.

## Overview

Starting from an initial Spring Boot setup (`HelloController`), this project evolves into a secured, validated, MySQL-backed REST API using **Spring Web**, **Spring Data JPA**, **Hibernate**, **Bean Validation**, **Spring Security**, and **JUnit / MockMvc**.

### Tech Stack

- **Language:** Java 21
- **Framework:** Spring Boot 4.1.1
  - `spring-boot-starter-webmvc`
  - `spring-boot-starter-data-jpa`
  - `spring-boot-starter-validation`
  - `spring-boot-starter-security`
  - `spring-boot-devtools`
  - `spring-boot-starter-webmvc-test`
- **Build Tool:** Apache Maven (Maven Wrapper `mvnw` / `mvnw.cmd` included)
- **Database:** MySQL (`mysql-connector-j`)
- **IDE:** IntelliJ IDEA

---

## Project Structure

```text
student-management/
├── pom.xml
├── mvnw / mvnw.cmd
├── README.md
└── src/
    ├── main/
    │   ├── java/com/example/ucs067/studentmanagement/
    │   │   ├── StudentManagementApplication.java
    │   │   ├── Student.java
    │   │   ├── Course.java
    │   │   ├── config/
    │   │   │   └── SecurityConfig.java
    │   │   ├── controller/
    │   │   │   └── HelloController.java
    │   │   ├── exception/
    │   │   │   └── GlobalExceptionHandler.java
    │   │   └── repository/
    │   │       ├── StudentRepository.java
    │   │       └── CourseRepository.java
    │   └── resources/
    │       └── application.properties
    └── test/
        └── java/com/example/ucs067/studentmanagement/
            └── StudentManagementApplicationTests.java
```

---

## Implementation Summary (Experiments 1–9)

1. **Experiments 1–2 (Environment & Project Setup):**
   - Installed and configured JDK 21, IntelliJ IDEA, Maven, and Spring Boot project structure (`com.example.ucs067:student-management`) on port `8081` with `GET /hello` in `HelloController`.
2. **Experiment 3 (In-Memory REST CRUD):**
   - Built `Student` model and `GET`, `POST`, `PUT`, and `DELETE` endpoints for `/students` using JSON serialization and `ResponseEntity`.
3. **Experiment 4 (MySQL & Spring Data JPA):**
   - Added `spring-boot-starter-data-jpa` and `mysql-connector-j`, configured `studentdb` datasource and Hibernate `ddl-auto=update`, converted `Student` to a `@Entity` (`students` table), and replaced the in-memory list with `StudentRepository`.
4. **Experiment 5 (Derived Queries, Pagination & Sorting):**
   - Added derived query methods (`findByName`, `findByNameContaining`, `findByEmail`) in `StudentRepository`, plus `/students/page` (`Pageable`) and `/students/sort/name` (`Sort`) endpoints.
5. **Experiment 6 (One-to-Many Relationship: Student – Course):**
   - Created the `Course` entity and `CourseRepository`.
   - Configured bidirectional `@OneToMany` (`Student`) and `@ManyToOne` (`Course`) mapping with `CascadeType.ALL`, `orphanRemoval = true`, `@JsonManagedReference`, and `@JsonBackReference` to prevent infinite JSON recursion.
   - Added `GET /courses` and `POST /students/{studentId}/courses`.
6. **Experiment 7 (Input Validation & Centralized Exception Handling):**
   - Added `spring-boot-starter-validation` and Bean Validation constraints (`@NotBlank`, `@Email`) on `Student`.
   - Enabled `@Valid` on `POST /students` and `PUT /students/{id}`.
   - Created `exception/GlobalExceptionHandler.java` (`@RestControllerAdvice`, `@ExceptionHandler(MethodArgumentNotValidException.class)`) returning HTTP `400 Bad Request` with field-level error messages.
7. **Experiment 8 (Auto-Generated IDs, cURL & Automated JUnit/MockMvc Testing):**
   - Switched `Student.id` to `Integer` with `@GeneratedValue(strategy = GenerationType.IDENTITY)` for MySQL `AUTO_INCREMENT`.
   - Verified full CRUD lifecycle via cURL and implemented automated integration tests in `StudentManagementApplicationTests` using `@SpringBootTest` and `@AutoConfigureMockMvc`.
8. **Experiment 9 (Basic Authentication with Spring Security):**
   - Added `spring-boot-starter-security` and configured local credentials (`admin` / `admin123`) in `application.properties`.
   - Created `config/SecurityConfig.java` with a `SecurityFilterChain` bean enabling HTTP Basic authentication, leaving `GET /hello` publicly accessible (`permitAll()`), and securing all other endpoints.

---

## API Endpoints

> **Authentication Note:** `GET /hello` is public. All other endpoints require **HTTP Basic Authentication** (default local credentials: `admin` / `admin123`).

| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/hello` | Public | Welcome/health check (`Hello, Spring Boot!`) |
| `GET` | `/student` | Basic Auth | Returns a sample `Student` JSON object |
| `GET` | `/students` | Basic Auth | List all students |
| `POST` | `/students` | Basic Auth | Create a new student (validated with `@Valid`) |
| `GET` | `/students/{id}` | Basic Auth | Get a student by ID |
| `PUT` | `/students/{id}` | Basic Auth | Update an existing student (validated with `@Valid`) |
| `DELETE` | `/students/{id}` | Basic Auth | Delete a student by ID |
| `GET` | `/students/search/name/{name}` | Basic Auth | Search students by exact name |
| `GET` | `/students/search/name/contains/{keyword}` | Basic Auth | Search students whose name contains keyword |
| `GET` | `/students/search/email/{email}` | Basic Auth | Search students by email |
| `GET` | `/students/sort/name` | Basic Auth | List all students sorted alphabetically by name |
| `GET` | `/students/page?page=0&size=2` | Basic Auth | Paginated list of students (`Pageable`) |
| `GET` | `/courses` | Basic Auth | List all courses |
| `POST` | `/students/{studentId}/courses` | Basic Auth | Add/enroll a course to a student |

### Example cURL Commands

```bash
# 1. Public endpoint (no credentials required)
curl -i http://localhost:8081/hello

# 2. Protected endpoint without credentials (returns 401 Unauthorized)
curl -i http://localhost:8081/students

# 3. Create a student with HTTP Basic Auth
curl -i -u admin:admin123 -X POST http://localhost:8081/students ^
  -H "Content-Type: application/json" ^
  -d "{\"name\":\"Rahul\",\"email\":\"rahul@example.com\"}"

# 4. Test validation error (returns 400 Bad Request with field messages)
curl -i -u admin:admin123 -X POST http://localhost:8081/students ^
  -H "Content-Type: application/json" ^
  -d "{\"name\":\"\",\"email\":\"not-an-email\"}"

# 5. Add a course to Student ID 1
curl -i -u admin:admin123 -X POST http://localhost:8081/students/1/courses ^
  -H "Content-Type: application/json" ^
  -d "{\"courseName\":\"Enterprise Java\",\"credits\":4}"
```

---

## Instructions for Running the Application

### Prerequisites

- **JDK:** 21
- **MySQL Server:** Running locally on port `3307` (or update the port in `application.properties`)
- **Maven:** Optional (`mvnw` / `mvnw.cmd` included)

### 1. Create the MySQL Database

```sql
CREATE DATABASE IF NOT EXISTS studentdb;
```

### 2. Configure Database Password

`src/main/resources/application.properties` reads the database password from the `DB_PASSWORD` environment variable (`spring.datasource.password=${DB_PASSWORD:your_password}`). Set `DB_PASSWORD` before running:

In PowerShell:
```powershell
$env:DB_PASSWORD="your_mysql_password"
```

### 3. Run the Application

On Windows:
```powershell
.\mvnw.cmd spring-boot:run
```

On macOS/Linux:
```bash
./mvnw spring-boot:run
```

Or open the project in **IntelliJ IDEA** and run `StudentManagementApplication.java`.

### 4. Run Automated Tests

With MySQL running and `DB_PASSWORD` set:
```powershell
.\mvnw.cmd test
```

---

## Key Concepts & Learning Outcomes

- **Spring Boot & REST Architecture:** Convention-over-configuration, `@SpringBootApplication`, `@RestController`, HTTP method mappings, `@PathVariable`, `@RequestBody`, and `ResponseEntity`.
- **Persistence with Spring Data JPA & Hibernate:** ORM mapping (`@Entity`, `@Table`, `@Id`, `@GeneratedValue`), `JpaRepository`, derived query methods, `Pageable`, and `Sort`.
- **Relational Mapping & JSON Serialization:** Bidirectional `@OneToMany` / `@ManyToOne` associations, cascading, orphan removal, and cycle prevention with `@JsonManagedReference` / `@JsonBackReference`.
- **Validation & Global Error Handling:** Bean Validation (`@NotBlank`, `@Email`, `@Valid`) paired with `@RestControllerAdvice` and `@ExceptionHandler` for clean `400 Bad Request` responses.
- **API Testing:** End-to-end verification using cURL and automated Spring Boot integration tests with `MockMvc`.
- **API Security:** Securing endpoints with `spring-boot-starter-security`, custom `SecurityFilterChain`, public vs. authenticated route matchers, and HTTP Basic authentication.

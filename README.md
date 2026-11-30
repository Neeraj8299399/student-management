# Student Management System (Enterprise Java Lab: Experiments 1–9)

## Project Introduction

A Spring Boot RESTful web application for managing students and their enrolled courses, built progressively across **Enterprise Java Lab Experiments 1–9**. Starting from an initial Spring Boot setup (`HelloController`), the application evolves into a secured, validated, MySQL-backed REST API using **Spring Web**, **Spring Data JPA**, **Hibernate**, **Bean Validation**, **Spring Security**, and **JUnit / MockMvc**.

This repository preserves the complete runnable Spring Boot Maven project at the root (`pom.xml`, `src/`, `mvnw`, `mvnw.cmd`, `.mvn/`, `.gitignore`) while organizing **Experiments 1–9** into separate folders (`Experiment-1/` through `Experiment-9/`), preserving historical Git snapshots (`ab44f1b`) where available and clearly referencing the shared cumulative implementation (`cd253c6`).

---

## Technologies Used

- **Language:** Java 21
- **Framework:** Spring Boot `4.1.1`
  - `spring-boot-starter-webmvc`
  - `spring-boot-starter-data-jpa`
  - `spring-boot-starter-validation`
  - `spring-boot-starter-security`
  - `spring-boot-devtools`
  - `spring-boot-starter-webmvc-test`
- **Build Tool:** Apache Maven (Maven Wrapper `mvnw` / `mvnw.cmd` included)
- **Database:** MySQL (`mysql-connector-j`)
- **Testing & Tools:** JUnit 5, `MockMvc`, `curl`, IntelliJ IDEA

---

## Complete Folder Structure

```text
student-management/
├── pom.xml
├── mvnw
├── mvnw.cmd
├── .gitignore
├── .mvn/
│   └── wrapper/
│       └── maven-wrapper.properties
├── README.md
├── src/
│   ├── main/
│   │   ├── java/com/example/ucs067/studentmanagement/
│   │   │   ├── StudentManagementApplication.java
│   │   │   ├── Student.java
│   │   │   ├── Course.java
│   │   │   ├── config/
│   │   │   │   └── SecurityConfig.java
│   │   │   ├── controller/
│   │   │   │   └── HelloController.java
│   │   │   ├── exception/
│   │   │   │   └── GlobalExceptionHandler.java
│   │   │   └── repository/
│   │   │       ├── StudentRepository.java
│   │   │       └── CourseRepository.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/com/example/ucs067/studentmanagement/
│           └── StudentManagementApplicationTests.java
├── Experiment-1/
│   ├── Source-Code/
│   ├── Experiment-Documentation/
│   └── Output-Screenshots/
├── Experiment-2/
│   ├── Source-Code/
│   ├── Experiment-Documentation/
│   └── Output-Screenshots/
├── Experiment-3/
│   ├── Source-Code/
│   ├── Experiment-Documentation/
│   └── Output-Screenshots/
├── Experiment-4/
│   ├── Source-Code/
│   ├── Experiment-Documentation/
│   └── Output-Screenshots/
├── Experiment-5/
│   ├── Source-Code/
│   ├── Experiment-Documentation/
│   └── Output-Screenshots/
├── Experiment-6/
│   ├── Source-Code/
│   ├── Experiment-Documentation/
│   └── Output-Screenshots/
├── Experiment-7/
│   ├── Source-Code/
│   ├── Experiment-Documentation/
│   └── Output-Screenshots/
├── Experiment-8/
│   ├── Source-Code/
│   ├── Experiment-Documentation/
│   └── Output-Screenshots/
└── Experiment-9/
    ├── Source-Code/
    ├── Experiment-Documentation/
    └── Output-Screenshots/
```

---

## Experiment 1–9 Descriptions & Links

| Experiment | Title | Source Code | Documentation | Screenshots |
| :--- | :--- | :--- | :--- | :--- |
| **Experiment 1** | Environment Setup & Spring Boot Initialization | [Source-Code](./Experiment-1/Source-Code/) | [Documentation](./Experiment-1/Experiment-Documentation/README.md) | [Screenshots](./Experiment-1/Output-Screenshots/) |
| **Experiment 2** | Spring Boot Configuration & `/hello` Endpoint | [Source-Code](./Experiment-2/Source-Code/) | [Documentation](./Experiment-2/Experiment-Documentation/README.md) | [Screenshots](./Experiment-2/Output-Screenshots/) |
| **Experiment 3** | RESTful CRUD Operations & `Student` Model | [Source-Code](./Experiment-3/Source-Code/) | [Documentation](./Experiment-3/Experiment-Documentation/README.md) | [Screenshots](./Experiment-3/Output-Screenshots/) |
| **Experiment 4** | MySQL Database & Spring Data JPA Integration | [Source-Code](./Experiment-4/Source-Code/) | [Documentation](./Experiment-4/Experiment-Documentation/README.md) | [Screenshots](./Experiment-4/Output-Screenshots/) |
| **Experiment 5** | Derived Queries, Sorting & Pagination | [Source-Code](./Experiment-5/Source-Code/) | [Documentation](./Experiment-5/Experiment-Documentation/README.md) | [Screenshots](./Experiment-5/Output-Screenshots/) |
| **Experiment 6** | One-to-Many Relationship (`Student` – `Course`) | [Source-Code](./Experiment-6/Source-Code/) | [Documentation](./Experiment-6/Experiment-Documentation/README.md) | [Screenshots](./Experiment-6/Output-Screenshots/) |
| **Experiment 7** | Input Validation & Centralized Exception Handling | [Source-Code](./Experiment-7/Source-Code/) | [Documentation](./Experiment-7/Experiment-Documentation/README.md) | [Screenshots](./Experiment-7/Output-Screenshots/) |
| **Experiment 8** | cURL API Testing & Automated JUnit/MockMvc Tests | [Source-Code](./Experiment-8/Source-Code/) | [Documentation](./Experiment-8/Experiment-Documentation/README.md) | [Screenshots](./Experiment-8/Output-Screenshots/) |
| **Experiment 9** | Basic Authentication with Spring Security | [Source-Code](./Experiment-9/Source-Code/) | [Documentation](./Experiment-9/Experiment-Documentation/README.md) | [Screenshots](./Experiment-9/Output-Screenshots/) |

### Summary of Experiments
1. **[Experiment 1 — Environment Setup & Project Initialization](./Experiment-1/Experiment-Documentation/README.md):** Configured JDK 21, IntelliJ IDEA, Maven (`pom.xml`), and `StudentManagementApplication.java` (`@SpringBootApplication`).
2. **[Experiment 2 — Configuration & `/hello` Endpoint](./Experiment-2/Experiment-Documentation/README.md):** Configured `server.port = 8081` in `application.properties` and implemented `GET /hello` in `HelloController`.
3. **[Experiment 3 — RESTful CRUD Operations](./Experiment-3/Experiment-Documentation/README.md):** Implemented `Student` model and `GET`, `POST`, `PUT`, `DELETE` endpoints under `/student` and `/students` with `ResponseEntity`.
4. **[Experiment 4 — MySQL & Spring Data JPA](./Experiment-4/Experiment-Documentation/README.md):** Added `spring-boot-starter-data-jpa` and `mysql-connector-j`, connected `jdbc:mysql://localhost:3307/studentdb`, annotated `Student` as `@Entity` (`students`), and added `StudentRepository` (`ab44f1b` historical snapshot preserved in `Experiment-4/Source-Code/`).
5. **[Experiment 5 — Derived Queries, Sorting & Pagination](./Experiment-5/Experiment-Documentation/README.md):** Added `findByName`, `findByNameContaining`, and `findByEmail` to `StudentRepository`, plus `/students/sort/name` (`Sort`) and `/students/page` (`Pageable`).
6. **[Experiment 6 — One-to-Many Entity Relationship](./Experiment-6/Experiment-Documentation/README.md):** Added `Course` and `CourseRepository`, bidirectional `@OneToMany` / `@ManyToOne` mapping with `CascadeType.ALL`, `orphanRemoval = true`, `@JsonManagedReference`, `@JsonBackReference`, `GET /courses`, and `POST /students/{studentId}/courses` (`ab44f1b` controller snapshot preserved in `Experiment-6/Source-Code/`).
7. **[Experiment 7 — Input Validation & Global Exception Handling](./Experiment-7/Experiment-Documentation/README.md):** Added `spring-boot-starter-validation`, `@NotBlank` / `@Email` on `Student`, `@Valid` on `POST`/`PUT` endpoints, and `GlobalExceptionHandler` (`@RestControllerAdvice`, `@ExceptionHandler(MethodArgumentNotValidException.class)`).
8. **[Experiment 8 — cURL Testing & Automated MockMvc Tests](./Experiment-8/Experiment-Documentation/README.md):** Updated `Student.id` to `Integer` with `@GeneratedValue(strategy = GenerationType.IDENTITY)` for MySQL `AUTO_INCREMENT`, verified CRUD via `curl`, and added JUnit 5 + `MockMvc` integration tests in `StudentManagementApplicationTests`.
9. **[Experiment 9 — Spring Security HTTP Basic Authentication](./Experiment-9/Experiment-Documentation/README.md):** Added `spring-boot-starter-security`, local demo credentials (`admin` / `admin123`) in `application.properties`, and `SecurityConfig` (`SecurityFilterChain`) leaving `GET /hello` public and securing all other routes.

---

## Implementation Details

> **Authentication Note:** `GET /hello` is public. All other endpoints require **HTTP Basic Authentication** (default local credentials: `admin` / `admin123`).

### API Endpoints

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
| `POST` | `/students/{studentId}/courses` | Basic Auth | Enroll a course to a student |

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

## Prerequisites

- **JDK:** 21
- **MySQL Server:** Running locally on port `3307` (or update `spring.datasource.url` in `src/main/resources/application.properties`)
- **Maven:** Optional (`mvnw` / `mvnw.cmd` included)

---

## How to Run the Application

1. **Create the MySQL Database:**
   ```sql
   CREATE DATABASE IF NOT EXISTS studentdb;
   ```
2. **Set the Database Password Environment Variable** (`src/main/resources/application.properties` uses `${DB_PASSWORD:your_password}`):
   ```powershell
   $env:DB_PASSWORD="your_mysql_password"
   ```
3. **Run the Spring Boot Application:**
   ```powershell
   .\mvnw.cmd spring-boot:run
   ```
   *(On macOS/Linux: `./mvnw spring-boot:run`, or run `StudentManagementApplication.java` in IntelliJ IDEA.)*
4. **Run Automated Tests** (requires MySQL running on port `3307` and `DB_PASSWORD` set):
   ```powershell
   .\mvnw.cmd test
   ```

---

## Learning Outcomes

- **Spring Boot & REST Architecture:** Convention-over-configuration, `@SpringBootApplication`, `@RestController`, HTTP method mappings, `@PathVariable`, `@RequestBody`, and `ResponseEntity`.
- **Persistence with Spring Data JPA & Hibernate:** ORM mapping (`@Entity`, `@Table`, `@Id`, `@GeneratedValue`), `JpaRepository`, derived query methods, `Pageable`, and `Sort`.
- **Relational Mapping & JSON Serialization:** Bidirectional `@OneToMany` / `@ManyToOne` associations, cascading, orphan removal, and cycle prevention with `@JsonManagedReference` / `@JsonBackReference`.
- **Validation & Global Error Handling:** Bean Validation (`@NotBlank`, `@Email`, `@Valid`) paired with `@RestControllerAdvice` and `@ExceptionHandler` for structured `400 Bad Request` responses.
- **API Testing:** End-to-end verification using `curl` and automated Spring Boot integration tests with `MockMvc`.
- **API Security:** Securing endpoints with `spring-boot-starter-security`, custom `SecurityFilterChain`, public vs. authenticated route matchers, and HTTP Basic authentication.

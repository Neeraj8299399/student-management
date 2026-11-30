# Student Management System (Enterprise Java Lab)

A Spring Boot RESTful web application for managing students and their enrolled courses, developed as part of the **Enterprise Java Lab (Experiments 1–9)**.

## Overview

This project starts from a basic Spring Boot setup (`HelloController`) and progressively builds out a complete backend service using **Spring Web**, **Spring Data JPA**, **Hibernate**, and **MySQL**. It supports CRUD operations on students, derived search queries, sorting, pagination, and a one-to-many relationship between students and courses.

### Tech Stack

- **Language:** Java 21
- **Framework:** Spring Boot 4.1.1 (`spring-boot-starter-webmvc`, `spring-boot-starter-data-jpa`, `spring-boot-devtools`)
- **Build Tool:** Apache Maven (Maven Wrapper included)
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
    │   │   ├── controller/
    │   │   │   └── HelloController.java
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

1. **Environment & Project Setup (Experiments 1–3):**
   - Configured JDK 21, IntelliJ IDEA, and Maven.
   - Initialized a Maven Spring Boot project (`com.example.ucs067:student-management`) with Spring Web and Spring Boot DevTools.
   - Configured server port `8081` in `src/main/resources/application.properties` and implemented `HelloController` with `GET /hello`.
2. **REST Endpoints & Model Serialization:**
   - Added `Student` POJO and `GET /student` endpoint returning JSON via Jackson serialization.
3. **Database & JPA Integration:**
   - Added `spring-boot-starter-data-jpa` and `mysql-connector-j` dependencies.
   - Configured MySQL datasource (`jdbc:mysql://localhost:3307/studentdb`) and Hibernate DDL auto-update in `application.properties`.
   - Annotated `Student` as a JPA `@Entity` mapped to the `students` table.
4. **Repository Layer & Full CRUD Operations:**
   - Created `StudentRepository` extending `JpaRepository<Student, Integer>`.
   - Implemented `GET`, `POST`, `PUT`, and `DELETE` endpoints under `/students` with proper HTTP responses (`200 OK`, `404 Not Found`).
5. **Derived Queries, Sorting, and Pagination:**
   - Added custom finder methods in `StudentRepository` (`findByName`, `findByNameContaining`, `findByEmail`).
   - Added sorting (`Sort.by("name")`) and pagination (`Pageable`) endpoints.
6. **Entity Relationships (`@OneToMany` / `@ManyToOne`):**
   - Created the `Course` entity with auto-generated primary keys (`GenerationType.IDENTITY`) and `CourseRepository`.
   - Linked `Student` (one) to `Course` (many) with `CascadeType.ALL`, `orphanRemoval = true`, and `@JsonManagedReference` / `@JsonBackReference` to prevent circular JSON serialization.

---

## API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/hello` | Health/welcome check (`Hello, Spring Boot!`) |
| `GET` | `/student` | Returns a sample hardcoded `Student` JSON object |
| `GET` | `/students` | List all students |
| `POST` | `/students` | Create a new student |
| `GET` | `/students/{id}` | Get a student by ID |
| `PUT` | `/students/{id}` | Update an existing student's name and email |
| `DELETE` | `/students/{id}` | Delete a student by ID |
| `GET` | `/students/search/name/{name}` | Search students by exact name |
| `GET` | `/students/search/name/contains/{keyword}` | Search students whose name contains keyword |
| `GET` | `/students/search/email/{email}` | Search students by email |
| `GET` | `/students/sort/name` | List all students sorted alphabetically by name |
| `GET` | `/students/page?page=0&size=5` | Paginated list of students (`Pageable`) |
| `GET` | `/courses` | List all courses |
| `POST` | `/students/{studentId}/courses` | Enroll/add a course to a student |

### Example Request Bodies

**Create Student (`POST /students`)**
```json
{
  "id": 1,
  "name": "Rahul",
  "email": "rahul@example.com"
}
```

**Add Course to Student (`POST /students/1/courses`)**
```json
{
  "courseName": "Enterprise Java",
  "credits": 4
}
```

---

## Instructions for Running the Application

### Prerequisites

- **Java Development Kit (JDK):** 21
- **MySQL Server:** Running locally (configured on port `3307` in `application.properties`)
- **Maven:** Optional (project includes `mvnw` / `mvnw.cmd`)

### 1. Create the MySQL Database

Connect to your MySQL server and create the database:

```sql
CREATE DATABASE IF NOT EXISTS studentdb;
```

### 2. Configure `application.properties`

Update `src/main/resources/application.properties` with your MySQL host, port, username, and password if they differ from the defaults:

```properties
spring.application.name=student-management
server.port=8081
spring.datasource.url=jdbc:mysql://localhost:3307/studentdb
spring.datasource.username=root
spring.datasource.password=<your-mysql-password>
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### 3. Run the Application

Using Maven Wrapper on Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

Or on macOS/Linux:

```bash
./mvnw spring-boot:run
```

Alternatively, open the project in **IntelliJ IDEA** and run `StudentManagementApplication.java`.

### 4. Verify

Open your browser or Postman and visit:

- `http://localhost:8081/hello`
- `http://localhost:8081/students`

---

## Key Concepts & Learning Outcomes

- **Spring Boot Architecture:** Understanding convention-over-configuration, `@SpringBootApplication`, component scanning, and embedded servlet containers.
- **RESTful API Design:** Building HTTP endpoints using `@RestController`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping`, `@PathVariable`, `@RequestBody`, and `ResponseEntity`.
- **Object-Relational Mapping (ORM) with JPA & Hibernate:** Mapping Java classes to relational database tables using `@Entity`, `@Table`, `@Id`, and `@GeneratedValue`.
- **Spring Data JPA Repositories:** Eliminating boilerplate DAO code with `JpaRepository`, derived query methods, `Sort`, and `Pageable`.
- **Entity Associations & JSON Serialization:** Modeling bidirectional `@OneToMany` / `@ManyToOne` relationships with cascading and resolving infinite recursion using `@JsonManagedReference` and `@JsonBackReference`.
- **Developer Productivity:** Using Spring Boot DevTools for fast restarts and externalized configuration via `application.properties`.

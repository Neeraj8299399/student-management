# Experiment 8: REST API Testing Using cURL and Automated Testing in Spring Boot

## 1. Experiment Title
REST API Testing Using cURL, Auto-Increment IDs, and Automated Spring Boot Tests (`MockMvc`)

## 2. Objective
To configure MySQL/JPA auto-increment student IDs, test the full CRUD lifecycle using `curl`, and automate endpoint verification with `@SpringBootTest`, `@AutoConfigureMockMvc`, and JUnit 5.

## 3. Concept & Implementation Overview
- [`Student.java`](../Source-Code/Student.java) (`cd253c6`) updates `id` to `@Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Integer id;` with `Integer` getter/setter and 2-argument constructor `Student(String name, String email)`.
- [`HelloController.java`](../Source-Code/HelloController.java) (`cd253c6`) updates `getStudent()` to `new Student("Rahul", "rahul@example.com")`.
- [`StudentManagementApplicationTests.java`](../Source-Code/StudentManagementApplicationTests.java) (`cd253c6`) uses `@SpringBootTest` + `@AutoConfigureMockMvc` and `MockMvc` to test:
  - `contextLoads()`
  - `helloEndpointReturnsMessage()` (`GET /hello` → `200 OK`, `"Hello, Spring Boot!"`)
  - `unauthenticatedStudentsRequestReturnsUnauthorized()` (`GET /students` → `401 Unauthorized`)
  - `invalidStudentDataReturnsBadRequest()` (`POST /students` with Basic Auth `admin:admin123` and invalid `name`/`email` → `400 Bad Request` with validation messages)
- Manual MySQL fix (one-time) updates `students.id` to `INT NOT NULL AUTO_INCREMENT` while preserving the `course.student_id` foreign key.

## 4. Source Files & Git History Notes
- [`Experiment-8/Source-Code/Student.java`](../Source-Code/Student.java) (`cd253c6`)
- [`Experiment-8/Source-Code/HelloController.java`](../Source-Code/HelloController.java) (`cd253c6`)
- [`Experiment-8/Source-Code/StudentManagementApplicationTests.java`](../Source-Code/StudentManagementApplicationTests.java) (`cd253c6`; replaces the initial `ab44f1b` `contextLoads()`-only test class)

## 5. Expected Output & Verification
- `curl` CRUD commands (`GET`, `POST`, `PUT`, `DELETE`, with `-u admin:admin123` when security is active) verify record creation, update, deletion, and `404` after delete.
- `.\mvnw.cmd test` runs all 4 tests in `StudentManagementApplicationTests` when MySQL (`localhost:3307/studentdb`) and `DB_PASSWORD` are configured.
- *(Output screenshots can be added to [`../Output-Screenshots/`](../Output-Screenshots/).)*

## 6. Learning Outcomes
- Test REST CRUD endpoints and HTTP status codes using `curl`.
- Align JPA `GenerationType.IDENTITY` with MySQL `AUTO_INCREMENT` and foreign keys.
- Write automated integration tests using `MockMvc` and JUnit 5.

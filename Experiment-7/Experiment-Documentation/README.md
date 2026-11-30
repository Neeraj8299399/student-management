# Experiment 7: Input Validation and Centralized Exception Handling

## 1. Experiment Title
Input Validation (`@Valid`, `@NotBlank`, `@Email`) and Centralized Exception Handling (`@RestControllerAdvice`, `@ExceptionHandler`)

## 2. Objective
To reject invalid student data (blank names, malformed email addresses) before persistence and return clean HTTP `400 Bad Request` JSON field error maps via a global exception handler.

## 3. Concept & Implementation Overview
- `pom.xml` adds `spring-boot-starter-validation`.
- `Student.java` validates `name` (`@NotBlank(message = "Student name is required")`) and `email` (`@NotBlank(message = "Student email is required")`, `@Email(message = "Please provide a valid email address")`).
  *(Note: In the final codebase `cd253c6`, `Student.id` uses `@GeneratedValue(strategy = GenerationType.IDENTITY)` on `Integer id` from Experiment 8 instead of `@Positive int id`.)*
- `HelloController.java` applies `@Valid @RequestBody` to `POST /students` (`addStudent`) and `PUT /students/{id}` (`updateStudent`).
- [`GlobalExceptionHandler.java`](../Source-Code/GlobalExceptionHandler.java) (`@RestControllerAdvice`) handles `MethodArgumentNotValidException` via `@ExceptionHandler`, collecting `getFieldErrors()` into a `Map<String, String>` and returning HTTP `400 Bad Request`.

## 4. Source Files & Git History Notes
- [`Experiment-7/Source-Code/GlobalExceptionHandler.java`](../Source-Code/GlobalExceptionHandler.java) (introduced in `cd253c6`).
- Shared updates in `cd253c6`:
  - [`pom.xml`](../../pom.xml) (`spring-boot-starter-validation`)
  - [`Student.java`](../../src/main/java/com/example/ucs067/studentmanagement/Student.java) (`@NotBlank`, `@Email`)
  - [`HelloController.java`](../../src/main/java/com/example/ucs067/studentmanagement/controller/HelloController.java) (`@Valid` on `POST` and `PUT`)

## 5. Expected Output & Verification
- Invalid `POST /students` or `PUT /students/{id}` (`{"name":"","email":"not-an-email"}`) returns HTTP `400 Bad Request`:
  ```json
  {
    "name": "Student name is required",
    "email": "Please provide a valid email address"
  }
  ```
- Failed `PUT` updates do not overwrite existing valid records.
- *(Output screenshots can be added to [`../Output-Screenshots/`](../Output-Screenshots/).)*

## 6. Learning Outcomes
- Apply Jakarta Bean Validation annotations and `@Valid`.
- Centralize REST API validation error formatting using `@RestControllerAdvice` and `@ExceptionHandler`.

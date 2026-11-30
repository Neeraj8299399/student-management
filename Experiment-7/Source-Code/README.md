# Experiment 7 — Source Code

- **[`GlobalExceptionHandler.java`](./GlobalExceptionHandler.java)**: `@RestControllerAdvice` handling `MethodArgumentNotValidException` and returning HTTP `400 Bad Request` field error maps, copied from [`src/main/java/com/example/ucs067/studentmanagement/exception/GlobalExceptionHandler.java`](../../src/main/java/com/example/ucs067/studentmanagement/exception/GlobalExceptionHandler.java).

**Shared updates introduced in `cd253c6` for Experiment 7:**
- `spring-boot-starter-validation` added in [`pom.xml`](../../pom.xml) (also copied in [`Experiment-9/Source-Code/pom.xml`](../../Experiment-9/Source-Code/pom.xml)).
- `@NotBlank` / `@Email` constraints added in [`Student.java`](../../src/main/java/com/example/ucs067/studentmanagement/Student.java) (copied in [`Experiment-8/Source-Code/Student.java`](../../Experiment-8/Source-Code/Student.java)).
- `@Valid @RequestBody` added on `POST /students` and `PUT /students/{id}` in [`HelloController.java`](../../src/main/java/com/example/ucs067/studentmanagement/controller/HelloController.java) (copied in [`Experiment-8/Source-Code/HelloController.java`](../../Experiment-8/Source-Code/HelloController.java)).

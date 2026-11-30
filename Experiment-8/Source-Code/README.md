# Experiment 8 — Source Code

This folder contains the `cd253c6` final versions updated for Experiment 8 (`AUTO_INCREMENT` IDs, `@Valid`, and automated `MockMvc` tests):
- **[`Student.java`](./Student.java)**: Updated to `@GeneratedValue(strategy = GenerationType.IDENTITY)` with `Integer id`, 2-arg constructor `Student(String name, String email)`, and `@NotBlank`/`@Email` validation.
- **[`HelloController.java`](./HelloController.java)**: Updated `getStudent()` to `new Student("Rahul", "rahul@example.com")` alongside `@Valid` CRUD endpoints.
- **[`StudentManagementApplicationTests.java`](./StudentManagementApplicationTests.java)**: JUnit 5 + `@SpringBootTest` + `@AutoConfigureMockMvc` tests (`contextLoads`, `helloEndpointReturnsMessage`, `unauthenticatedStudentsRequestReturnsUnauthorized`, `invalidStudentDataReturnsBadRequest`).

> **Historical note:** Prior to `cd253c6`, commit `ab44f1b` had only `contextLoads()` in `StudentManagementApplicationTests.java` and manual `int id` in [`Experiment-4/Source-Code/Student.java`](../../Experiment-4/Source-Code/Student.java).

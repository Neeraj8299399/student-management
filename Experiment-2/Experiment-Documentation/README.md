# Experiment 2: Spring Boot Configuration and First REST Endpoint (`/hello`)

## 1. Experiment Title
Spring Boot Configuration (`server.port = 8081`) and First REST Endpoint (`/hello`)

## 2. Objective
To configure the application port in `application.properties` and expose the `/hello` GET endpoint using `@RestController` and `@GetMapping`.

## 3. Concept & Implementation Overview
- `application.properties` sets `spring.application.name=student-management` and `server.port = 8081`.
- `HelloController` (`@RestController`) maps `GET /hello` via `@GetMapping("/hello")` to `hello()`, returning `"Hello, Spring Boot!"`.

## 4. Implementation Steps
1. Set `spring.application.name=student-management` and `server.port = 8081` in [`src/main/resources/application.properties`](../../src/main/resources/application.properties).
2. Annotate `HelloController` with `@RestController`.
3. Add `@GetMapping("/hello")` returning `"Hello, Spring Boot!"`.
4. Start the application and request `http://localhost:8081/hello`.

## 5. Source Files & Git History Notes
- No separate Experiment 2 snapshot exists in Git history (`ab44f1b` contains the combined Experiments 1–6 codebase).
- Shared implementation:
  - [`HelloController.java`](../../src/main/java/com/example/ucs067/studentmanagement/controller/HelloController.java) (`ab44f1b` snapshot in [`Experiment-6/Source-Code/HelloController.java`](../../Experiment-6/Source-Code/HelloController.java))
  - [`application.properties`](../../src/main/resources/application.properties) (`ab44f1b` snapshot in [`Experiment-4/Source-Code/application.properties`](../../Experiment-4/Source-Code/application.properties))

## 6. Expected Output & Verification
- `curl -i http://localhost:8081/hello` returns HTTP `200 OK` with body `Hello, Spring Boot!`.
- *(Output screenshots can be added to [`../Output-Screenshots/`](../Output-Screenshots/).)*

## 7. Learning Outcomes
- Customize server ports via `application.properties`.
- Create HTTP GET endpoints using `@RestController` and `@GetMapping`.

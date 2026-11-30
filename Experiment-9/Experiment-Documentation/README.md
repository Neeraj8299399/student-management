# Experiment 9: Basic Authentication to the API with Spring Security

## 1. Experiment Title
Securing the REST API with Spring Security and HTTP Basic Authentication

## 2. Objective
To add `spring-boot-starter-security`, configure demonstration credentials in `application.properties`, and define a `SecurityFilterChain` that permits `GET /hello` publicly while protecting all other endpoints with HTTP Basic Authentication.

## 3. Concept & Implementation Overview
- [`pom.xml`](../Source-Code/pom.xml) adds `spring-boot-starter-security`.
- [`application.properties`](../Source-Code/application.properties) configures `spring.security.user.name=admin` and `spring.security.user.password=admin123` for local lab demonstration.
- [`SecurityConfig.java`](../Source-Code/SecurityConfig.java) (`@Configuration`) defines a `@Bean SecurityFilterChain`:
  - Disables CSRF (`.csrf(csrf -> csrf.disable())`) for stateless HTTP Basic API testing.
  - Allows unauthenticated `GET /hello` (`.requestMatchers(HttpMethod.GET, "/hello").permitAll()`).
  - Requires authentication for all other requests (`.anyRequest().authenticated()`).
  - Enables HTTP Basic auth (`.httpBasic(withDefaults())`).

## 4. Source Files & Git History Notes
- [`Experiment-9/Source-Code/SecurityConfig.java`](../Source-Code/SecurityConfig.java) (introduced in `cd253c6`).
- [`Experiment-9/Source-Code/application.properties`](../Source-Code/application.properties) (`cd253c6` with `spring.security.user.*`).
- [`Experiment-9/Source-Code/pom.xml`](../Source-Code/pom.xml) (`cd253c6` with `spring-boot-starter-security`).
- Security `MockMvc` tests are in [`Experiment-8/Source-Code/StudentManagementApplicationTests.java`](../../Experiment-8/Source-Code/StudentManagementApplicationTests.java) (`src/test/...`).

## 5. Expected Output & Verification
- `curl -i http://localhost:8081/hello` → `200 OK` (`Hello, Spring Boot!`)
- `curl -i http://localhost:8081/students` → `401 Unauthorized`
- `curl -i -u admin:admin123 http://localhost:8081/students` → `200 OK` with JSON student records
- `curl -i -u admin:wrong123 http://localhost:8081/students` → `401 Unauthorized`
- *(Output screenshots can be added to [`../Output-Screenshots/`](../Output-Screenshots/).)*

## 6. Learning Outcomes
- Enable Spring Security in a Spring Boot REST application.
- Configure endpoint access rules (`permitAll()` vs. `authenticated()`) and HTTP Basic authentication using `SecurityFilterChain`.

# Experiment 9 — Source Code

This folder contains the `cd253c6` Spring Security configuration and final Maven/properties setup:
- **[`SecurityConfig.java`](./SecurityConfig.java)**: `@Configuration` defining `SecurityFilterChain` (disables CSRF for local Basic Auth testing, permits `GET /hello`, requires authentication for all other endpoints, enables `.httpBasic(withDefaults())`), copied from [`src/main/java/com/example/ucs067/studentmanagement/config/SecurityConfig.java`](../../src/main/java/com/example/ucs067/studentmanagement/config/SecurityConfig.java).
- **[`application.properties`](./application.properties)**: Final configuration adding `spring.security.user.name=admin` and `spring.security.user.password=admin123`.
- **[`pom.xml`](./pom.xml)**: Final Maven configuration adding `spring-boot-starter-security` alongside `spring-boot-starter-validation`.

**Related security tests:**
- `unauthenticatedStudentsRequestReturnsUnauthorized()` and Basic Auth headers in [`Experiment-8/Source-Code/StudentManagementApplicationTests.java`](../../Experiment-8/Source-Code/StudentManagementApplicationTests.java) (original at [`src/test/.../StudentManagementApplicationTests.java`](../../src/test/java/com/example/ucs067/studentmanagement/StudentManagementApplicationTests.java)).

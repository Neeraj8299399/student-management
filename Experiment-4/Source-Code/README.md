# Experiment 4 — Source Code

This folder contains the historical pre-validation / pre-security snapshot from Git commit `ab44f1b`:
- **[`pom.xml`](./pom.xml)** (`ab44f1b`): Includes `spring-boot-starter-data-jpa`, `mysql-connector-j`, `spring-boot-starter-webmvc`, `spring-boot-devtools`, and `spring-boot-starter-webmvc-test`.
- **[`application.properties`](./application.properties)** (`ab44f1b`): Configures `server.port = 8081`, `jdbc:mysql://localhost:3307/studentdb`, `spring.jpa.hibernate.ddl-auto=update`, and `spring.jpa.show-sql=true` (without Experiment 9 security properties).
- **[`Student.java`](./Student.java)** (`ab44f1b`): JPA `@Entity` mapped to `students` with manual `@Id private int id` (before Experiment 7 validation annotations and Experiment 8 `@GeneratedValue`).

**Shared files in the runnable project:**
- [`StudentRepository.java`](../../src/main/java/com/example/ucs067/studentmanagement/repository/StudentRepository.java) (placed in [`Experiment-5/Source-Code/`](../../Experiment-5/Source-Code/))
- [`HelloController.java`](../../Experiment-6/Source-Code/HelloController.java) (`ab44f1b` snapshot) / [`src/.../HelloController.java`](../../src/main/java/com/example/ucs067/studentmanagement/controller/HelloController.java) (final)

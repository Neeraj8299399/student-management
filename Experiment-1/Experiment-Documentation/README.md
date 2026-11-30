# Experiment 1: Environment Setup and Spring Boot Project Initialization

## 1. Experiment Title
Environment Setup and Spring Boot Project Initialization (`student-management`)

## 2. Objective
To configure JDK 21, IntelliJ IDEA, and Apache Maven, and initialize the Spring Boot 4.1.1 project (`com.example.ucs067:student-management`) with `StudentManagementApplication.java`.

## 3. Concept & Implementation Overview
Spring Boot uses `spring-boot-starter-parent` (`4.1.1`) for dependency management and `@SpringBootApplication` to enable auto-configuration and component scanning across `com.example.ucs067.studentmanagement`.

- **Entry point:** [`StudentManagementApplication.java`](../Source-Code/StudentManagementApplication.java) invokes `SpringApplication.run(StudentManagementApplication.class, args)`.
- **Build configuration:** Root [`pom.xml`](../../pom.xml) (historical pre-validation/security snapshot `ab44f1b` preserved in [`Experiment-4/Source-Code/pom.xml`](../../Experiment-4/Source-Code/pom.xml)) configures Java 21, Maven Wrapper (`mvnw` / `mvnw.cmd`), and Spring Boot starters.

## 4. Implementation Steps
1. Install JDK 21 and IntelliJ IDEA.
2. Initialize a Maven project (`com.example.ucs067:student-management`) inheriting from `spring-boot-starter-parent` `4.1.1`.
3. Create `StudentManagementApplication` annotated with `@SpringBootApplication`.
4. Verify Maven compilation with `.\mvnw.cmd test-compile` or IntelliJ IDEA.

## 5. Source Files & Git History Notes
- [`Experiment-1/Source-Code/StudentManagementApplication.java`](../Source-Code/StudentManagementApplication.java) (unchanged across `ab44f1b` and `cd253c6`).
- No separate Experiment 1 commit exists in Git history; the runnable Maven project lives at the repository root ([`pom.xml`](../../pom.xml), [`src/`](../../src/)).

## 6. Expected Output & Verification
- `.\mvnw.cmd test-compile` compiles cleanly (`BUILD SUCCESS`).
- Starting `StudentManagementApplication` launches the embedded server.
- *(Output screenshots can be added to [`../Output-Screenshots/`](../Output-Screenshots/).)*

## 7. Learning Outcomes
- Configure a Java 21 Spring Boot Maven workspace.
- Understand `@SpringBootApplication` and Maven starter dependency inheritance.

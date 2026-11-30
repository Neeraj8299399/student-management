# Experiment 4: MySQL Database and Spring Data JPA Integration

## 1. Experiment Title
MySQL Persistence with Spring Data JPA and Hibernate

## 2. Objective
To persist `Student` entities in MySQL (`studentdb`) using `spring-boot-starter-data-jpa`, `mysql-connector-j`, and `StudentRepository`.

## 3. Concept & Implementation Overview
- `pom.xml` adds `spring-boot-starter-data-jpa` and `mysql-connector-j`.
- `application.properties` configures `jdbc:mysql://localhost:3307/studentdb`, `spring.datasource.username=root`, `spring.datasource.password=${DB_PASSWORD:your_password}`, `spring.jpa.hibernate.ddl-auto=update`, and `spring.jpa.show-sql=true`.
- `Student.java` is annotated with `@Entity` and `@Table(name = "students")`.
- `StudentRepository extends JpaRepository<Student, Integer>` provides database CRUD methods injected into `HelloController`.

## 4. Source Files & Git History Notes
Preserved historical `ab44f1b` files (prior to Experiment 7 validation, Experiment 8 `AUTO_INCREMENT`, and Experiment 9 security):
- [`pom.xml`](../Source-Code/pom.xml) (`ab44f1b`)
- [`application.properties`](../Source-Code/application.properties) (`ab44f1b`)
- [`Student.java`](../Source-Code/Student.java) (`ab44f1b`, with `@Id private int id` and `Student(int id, String name, String email)`)

Shared repository & controller:
- [`StudentRepository.java`](../../Experiment-5/Source-Code/StudentRepository.java) (original at [`src/.../StudentRepository.java`](../../src/main/java/com/example/ucs067/studentmanagement/repository/StudentRepository.java))
- [`HelloController.java`](../../Experiment-6/Source-Code/HelloController.java) (`ab44f1b` snapshot)

## 5. Expected Output & Verification
- On startup with MySQL running on port `3307`, Hibernate creates/updates the `students` table and logs SQL statements (`show-sql=true`).
- *(Output screenshots can be added to [`../Output-Screenshots/`](../Output-Screenshots/).)*

## 6. Learning Outcomes
- Configure MySQL datasources and Hibernate properties.
- Map Java objects to relational tables with JPA and `JpaRepository`.

# Experiment 6 — Source Code

- **[`Course.java`](./Course.java)**: JPA `@Entity` (`@ManyToOne` + `@JsonBackReference` linking to `Student`), copied from [`src/main/java/com/example/ucs067/studentmanagement/Course.java`](../../src/main/java/com/example/ucs067/studentmanagement/Course.java).
- **[`CourseRepository.java`](./CourseRepository.java)**: `JpaRepository<Course, Integer>`, copied from [`src/main/java/com/example/ucs067/studentmanagement/repository/CourseRepository.java`](../../src/main/java/com/example/ucs067/studentmanagement/repository/CourseRepository.java).
- **[`HelloController.java`](./HelloController.java)** (`ab44f1b` historical snapshot): Pre-validation controller implementing `GET /courses` and `POST /students/{studentId}/courses`, plus `new Student(1, "Rahul", "rahul@example.com")`.

**Related shared file:**
- `Student.java` (`@OneToMany` + `@JsonManagedReference`) at `ab44f1b`: [`Experiment-4/Source-Code/Student.java`](../../Experiment-4/Source-Code/Student.java) (final version in [`src/.../Student.java`](../../src/main/java/com/example/ucs067/studentmanagement/Student.java)).

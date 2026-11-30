# Experiment 6: One-to-Many Relationship (`Student` – `Course`)

## 1. Experiment Title
Bidirectional `@OneToMany` and `@ManyToOne` Mapping Between `Student` and `Course`

## 2. Objective
To model a one-to-many relationship where a `Student` can enroll in multiple `Course` entities, prevent infinite JSON recursion with Jackson annotations, and expose endpoints to manage courses.

## 3. Concept & Implementation Overview
- `Course.java` (`@Entity`) defines `@Id @GeneratedValue(strategy = GenerationType.IDENTITY) private int id`, `courseName`, `credits`, and `@ManyToOne @JsonBackReference private Student student`.
- `Student.java` defines `@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true) @JsonManagedReference private List<Course> courses = new ArrayList<>()`.
- `CourseRepository extends JpaRepository<Course, Integer>`.
- `HelloController.java` exposes:
  - `GET /courses` (`courseRepository.findAll()`)
  - `POST /students/{studentId}/courses` (`addCourseToStudent`) attaching the student and saving the course (or returning `404 Not Found`).

## 4. Source Files & Git History Notes
- [`Experiment-6/Source-Code/Course.java`](../Source-Code/Course.java) (unchanged across `ab44f1b` and `cd253c6`)
- [`Experiment-6/Source-Code/CourseRepository.java`](../Source-Code/CourseRepository.java) (unchanged across `ab44f1b` and `cd253c6`)
- [`Experiment-6/Source-Code/HelloController.java`](../Source-Code/HelloController.java) (`ab44f1b` historical snapshot before `@Valid` was added in `cd253c6`)
- Related `Student.java` (`ab44f1b` snapshot in [`Experiment-4/Source-Code/Student.java`](../../Experiment-4/Source-Code/Student.java); final in [`src/.../Student.java`](../../src/main/java/com/example/ucs067/studentmanagement/Student.java))

## 5. Expected Output & Verification
- `POST /students/1/courses` creates a `course` row linked via `student_id`, and `GET /students/1` nests `"courses": [...]` without cyclic JSON errors.
- *(Output screenshots can be added to [`../Output-Screenshots/`](../Output-Screenshots/).)*

## 6. Learning Outcomes
- Implement `@OneToMany` / `@ManyToOne` JPA relationships with cascading and orphan removal.
- Break JSON reference cycles using `@JsonManagedReference` and `@JsonBackReference`.

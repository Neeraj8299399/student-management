# Experiment 3: RESTful CRUD Operations and JSON Serialization

## 1. Experiment Title
RESTful CRUD Operations (`GET`, `POST`, `PUT`, `DELETE`) for `Student`

## 2. Objective
To implement the `Student` model and expose RESTful Create, Read, Update, and Delete endpoints (`/student`, `/students`, `/students/{id}`) returning JSON and `ResponseEntity` status codes.

## 3. Concept & Implementation Overview
In `HelloController.java`:
- `GET /student` returns a sample `Student` (`"Rahul"`, `"rahul@example.com"`).
- `GET /students` returns all `Student` records (`List<Student>`).
- `GET /students/{id}` returns `ResponseEntity.ok(student)` or `ResponseEntity.notFound().build()` (`404`).
- `POST /students` accepts `@RequestBody Student` and persists/returns the created record.
- `PUT /students/{id}` updates `name` and `email`, returning `200 OK` or `404 Not Found`.
- `DELETE /students/{id}` deletes a student and returns `"Student deleted successfully"` (`200 OK`) or `404 Not Found`.

## 4. Source Files & Git History Notes
- No separate pre-JPA (in-memory) Experiment 3 commit exists in Git history (`ab44f1b` already integrates MySQL/JPA from Experiment 4).
- Shared implementation:
  - [`Student.java`](../../src/main/java/com/example/ucs067/studentmanagement/Student.java) (`ab44f1b` version in [`Experiment-4/Source-Code/Student.java`](../../Experiment-4/Source-Code/Student.java))
  - [`HelloController.java`](../../src/main/java/com/example/ucs067/studentmanagement/controller/HelloController.java) (`ab44f1b` version in [`Experiment-6/Source-Code/HelloController.java`](../../Experiment-6/Source-Code/HelloController.java))

## 5. Expected Output & Verification
- CRUD requests serialize and deserialize JSON via Jackson and return `200 OK` or `404 Not Found` appropriately.
- *(Output screenshots can be added to [`../Output-Screenshots/`](../Output-Screenshots/).)*

## 6. Learning Outcomes
- Map HTTP methods with `@GetMapping`, `@PostMapping`, `@PutMapping`, and `@DeleteMapping`.
- Extract route parameters (`@PathVariable`) and JSON payloads (`@RequestBody`) and return `ResponseEntity`.

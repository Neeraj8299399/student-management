# Experiment 3 — Source Code

No separate pre-JPA (in-memory) Experiment 3 snapshot exists in Git history (`ab44f1b` already contains the MySQL/JPA integration from Experiment 4 and the `Course` relationship from Experiment 6).

Rather than inventing or duplicating older code, the RESTful CRUD endpoints and `Student` model live in the shared Spring Boot project:
- **REST CRUD endpoints (`/student`, `/students`, `/students/{id}`):** [`HelloController.java`](../../src/main/java/com/example/ucs067/studentmanagement/controller/HelloController.java) (earliest historical snapshot `ab44f1b`: [`Experiment-6/Source-Code/HelloController.java`](../../Experiment-6/Source-Code/HelloController.java))
- **`Student` model:** [`Student.java`](../../src/main/java/com/example/ucs067/studentmanagement/Student.java) (earliest historical snapshot `ab44f1b`: [`Experiment-4/Source-Code/Student.java`](../../Experiment-4/Source-Code/Student.java))

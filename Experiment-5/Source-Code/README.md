# Experiment 5 — Source Code

- **[`StudentRepository.java`](./StudentRepository.java)**: Copied from [`src/main/java/com/example/ucs067/studentmanagement/repository/StudentRepository.java`](../../src/main/java/com/example/ucs067/studentmanagement/repository/StudentRepository.java) (unchanged across `ab44f1b` and `cd253c6`). Declares derived queries `findByName`, `findByNameContaining`, and `findByEmail`.

**Shared controller endpoints (`Sort` and `Pageable`):**
- `/students/page`, `/students/sort/name`, `/students/search/name/{name}`, `/students/search/name/contains/{keyword}`, and `/students/search/email/{email}` are implemented in [`HelloController.java`](../../src/main/java/com/example/ucs067/studentmanagement/controller/HelloController.java) (see [`Experiment-6/Source-Code/HelloController.java`](../../Experiment-6/Source-Code/HelloController.java) for the `ab44f1b` version).

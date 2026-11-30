# Experiment 5: Derived Queries, Sorting, and Pagination

## 1. Experiment Title
Derived Finder Methods, Sorting (`Sort`), and Pagination (`Pageable`) in Spring Data JPA

## 2. Objective
To query students by exact name, partial name, or email using Spring Data JPA derived methods, and support sorted and paginated responses.

## 3. Concept & Implementation Overview
- [`StudentRepository.java`](../Source-Code/StudentRepository.java) defines:
  - `List<Student> findByName(String name)`
  - `List<Student> findByNameContaining(String keyword)`
  - `List<Student> findByEmail(String email)`
- `HelloController.java` exposes:
  - `GET /students/search/name/{name}`
  - `GET /students/search/name/contains/{keyword}`
  - `GET /students/search/email/{email}`
  - `GET /students/sort/name` (`studentRepository.findAll(Sort.by("name"))`)
  - `GET /students/page` (`Page<Student>` via `Pageable`)

## 4. Source Files
- [`Experiment-5/Source-Code/StudentRepository.java`](../Source-Code/StudentRepository.java) (unchanged across `ab44f1b` and `cd253c6`).
- Shared controller endpoints in [`HelloController.java`](../../src/main/java/com/example/ucs067/studentmanagement/controller/HelloController.java) (`ab44f1b` snapshot in [`Experiment-6/Source-Code/HelloController.java`](../../Experiment-6/Source-Code/HelloController.java)).

## 5. Expected Output & Verification
- Search endpoints return matching `Student` JSON lists; `/students/sort/name` orders alphabetically by `name`; `/students/page?page=0&size=2` returns a `Page<Student>` JSON payload.
- *(Output screenshots can be added to [`../Output-Screenshots/`](../Output-Screenshots/).)*

## 6. Learning Outcomes
- Author Spring Data JPA derived queries without writing manual SQL.
- Implement server-side sorting (`Sort`) and pagination (`Pageable`).

# Experiment 2 — Source Code

No separate Experiment 2 snapshot exists in Git history because Experiments 1–6 were committed together in `ab44f1b` and later extended in `cd253c6`.

Rather than duplicating identical files, the Experiment 2 implementation is located in the shared runnable Spring Boot project:
- **`GET /hello` endpoint (`hello()`):** [`HelloController.java`](../../src/main/java/com/example/ucs067/studentmanagement/controller/HelloController.java) (see [`Experiment-6/Source-Code/HelloController.java`](../../Experiment-6/Source-Code/HelloController.java) for the earliest `ab44f1b` controller snapshot)
- **Server port (`server.port = 8081`) & application name:** [`application.properties`](../../src/main/resources/application.properties) (see [`Experiment-4/Source-Code/application.properties`](../../Experiment-4/Source-Code/application.properties) for the `ab44f1b` snapshot)

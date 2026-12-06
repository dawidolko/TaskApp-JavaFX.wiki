# FAQ

### Which Java version do I need?

JDK 21. The README badge says Java 17+, but `pom.xml` compiles with `source` and `target` 21 and the Docker image uses Temurin 21.

### Do I need MariaDB to try the app?

No. At startup `DatabaseManager` tries `localhost:3306` as `root` with an empty password. If that fails it creates an H2 database in `~/RozowiApp/` and loads the bundled schema and sample data. Delete that folder to reset the H2 data.

### My MariaDB has a root password and the app ignores it. Why?

The URL, user and password are constants in `CODE/App/src/main/java/pl/rozowi/app/database/DatabaseManager.java`. If the connection with an empty root password fails, the app quietly switches to H2. Change the constants or create a matching account.

### Why does `mvn test` not run any tests?

The Surefire plugin in `pom.xml` is configured with `<skip>true</skip>`. Remove that line (or run the test classes from your IDE) to execute the JUnit tests.

### Does the Docker compose setup connect the app to the MySQL container?

Not as written. The container listens on host port 3307 and has its own credentials, while the app (running with `network_mode: host`) looks for MariaDB on port 3306 with an empty root password. In practice the containerised app falls back to H2 unless you change `DatabaseManager`.

### How do roles map to dashboards?

`role_id` in the `users` table decides the view: 1 Administrator, 2 Manager ("Kierownik"), 3 Team Leader, 4 Employee ("Pracownik"). Role names in the seeder are in Polish.

### What is the `PDF/INF_ROZOWI-module-raports` folder?

An older report module kept as a course deliverable. It is built against iText 5, the application does not use it, and the MIT licence does not cover it. The app generates PDFs with OpenPDF. See [`CREDITS.md`](https://github.com/dawidolko/TaskApp-JavaFX/blob/main/CREDITS.md).

### Is the documentation in English?

The README and code comments are in English. The Word documents in `DOC/` and `DAILY/`, the Docker README and the seeded data are in Polish.

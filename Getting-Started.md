# Getting Started

## Prerequisites

- JDK 21 (the compiler plugin uses `source` and `target` 21)
- Maven 3.8+ or the bundled wrapper `CODE/App/mvnw`
- Optional: MariaDB or MySQL on `localhost:3306`. Without it the app uses an embedded H2 database.

## Clone

```bash
git clone https://github.com/dawidolko/TaskApp-JavaFX.git
cd TaskApp-JavaFX
```

## Database (MariaDB mode)

The app connects to `jdbc:mariadb://localhost:3306/it_task_management` as `root` with an empty password (hard-coded in `DatabaseManager`). Load the schema and sample data:

```bash
mysql -u root -p < SQL/migration.sql
mysql -u root -p < SQL/seeder.sql
```

`migration.sql` creates the `it_task_management` database itself.

If MariaDB is not reachable at startup, skip this step: the app creates an H2 database in `~/RozowiApp/` and runs the bundled migration and seeder from `src/main/resources/db/` on first start.

## Run

```bash
cd CODE/App
mvn clean javafx:run
```

The wrapper works the same way: `./mvnw clean javafx:run` (or `mvnw.cmd` on Windows).

![Login window: user name, password and the sign-in button](https://raw.githubusercontent.com/dawidolko/TaskApp-JavaFX/main/GUI/IMG/Login.png)

## Build

```bash
cd CODE/App
mvn clean package
```

`package` produces `target/App-1.0-SNAPSHOT.jar` and a fat jar `target/App-1.0-SNAPSHOT-with-dependencies.jar` (shade plugin), copies dependencies to `target/lib` and generates Javadoc into `target/apidocs`.

## Tests

Tests live in `CODE/App/src/test/java/pl/rozowi/app/` (DAO tests, `DatabaseManagerTest`, `ModelsTest`, service tests). They switch `DatabaseManager` to an H2 URL, so they need no database server.

```bash
cd CODE/App
mvn test
```

Note: the Surefire plugin in `pom.xml` has `<skip>true</skip>`, so `mvn test` skips them as configured. See [[FAQ]].

## Docker

A Docker setup for building the app next to a MySQL container is described on [[Deployment]].

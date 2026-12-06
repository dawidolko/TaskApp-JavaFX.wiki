# Architecture

## Folder structure

```text
TaskApp-JavaFX/
├── CODE/App/                      Maven project
│   ├── pom.xml
│   └── src/
│       ├── main/java/pl/rozowi/app/
│       │   ├── MainApplication.java   entry point, scene switching
│       │   ├── controllers/           one controller per view (Admin*, Manager*, TeamLeader*, User*, Login, Register...)
│       │   ├── dao/                   Project, Report, Role, Settings, Task, TaskActivity, TaskAssignment, Team, TeamMember, User
│       │   ├── database/              DatabaseManager (MariaDB or embedded H2)
│       │   ├── models/                domain objects
│       │   ├── services/              login, registration, password change, activity, PDF reports
│       │   └── util/                  Session, ThemeManager, DefaultViewManager, TaskEditDialog
│       ├── main/resources/
│       │   ├── fxml/                  login, register, SplashScreen, admin/, manager/, teamleader/, user/
│       │   ├── css/  images/
│       │   └── db/migration, db/seeder  SQL run on first start in H2 mode
│       └── test/java/pl/rozowi/app/   dao/, database/, models/, services/
├── SQL/          migration.sql, seeder.sql, ERD (drawio, png)
├── UML/          use case, activity and sequence diagrams
├── GUI/          interface mock-up and screenshots
├── JAVA_DOCS/    generated Javadoc
├── DOC/  DAILY/  documentation and sprint template (Word)
├── PDF/          older report module, not used by the app (see CREDITS.md)
└── .tools/docker/  Dockerfile and docker-compose.yml
```

## Main modules

- **MainApplication** initialises the database, shows the splash screen (1440x900 minimum window) and offers `switchScene`, which also passes the logged-in user to dashboard controllers.
- **LoginController** checks credentials through `LoginService` (SHA-256 hash comparison) and routes by `role_id`: 1 Administrator, 2 Manager, 3 Team Leader, 4 Employee.
- **DAO layer** holds all SQL. Each DAO opens its connection through `DatabaseManager.getConnection()`.
- **DatabaseManager** probes MariaDB on `localhost:3306` once at class load. If it answers, the app uses the `it_task_management` database; otherwise it uses an H2 file database in `~/RozowiApp` and seeds it from the classpath scripts. Tests set an H2 URL with `setTestUrl`.
- **Services** wrap logic shared by controllers: activity logging, registration rules, password change and PDF reports with OpenPDF.

## Data flow

```mermaid
flowchart LR
    U[User] --> L[login.fxml / LoginController]
    L --> S[LoginService]
    S --> DAO[UserDAO]
    L -->|role_id| V{Dashboard}
    V --> A[admin/*.fxml]
    V --> M[manager/*.fxml]
    V --> T[teamleader/*.fxml]
    V --> E[user/*.fxml]
    A & M & T & E --> C[Controllers]
    C --> D[DAO classes]
    C --> R[ReportService - OpenPDF]
    D --> DM[DatabaseManager]
    DM -->|MariaDB reachable| MDB[(MariaDB it_task_management)]
    DM -->|otherwise| H2[(H2 in ~/RozowiApp)]
```

## Schema

The tables are defined in [`SQL/migration.sql`](https://github.com/dawidolko/TaskApp-JavaFX/blob/main/SQL/migration.sql); the ERD is in `SQL/erd.drawio` with PNG exports `erd1.png` and `erd2.png`. The seeder fills roles, groups, users, teams, projects and tasks with sample data.

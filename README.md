# copilot-sample-project

React + jQuery login screen served by a **Spring Boot 3 / Java 17** application.

---

## Project structure

```
copilot-sample-project/
├── pom.xml                               Maven build descriptor
├── mvnw / mvnw.cmd                       Maven Wrapper (no global Maven needed)
├── src/
│   ├── main/
│   │   ├── java/com/sampleproject/login/
│   │   │   └── LoginApplication.java     Spring Boot entry point
│   │   └── resources/
│   │       ├── application.properties    Port = 8080
│   │       └── static/                   Served at http://localhost:8080/
│   │           ├── index.html
│   │           ├── js/app.js             React component + jQuery UX
│   │           ├── css/styles.css        Runtime styles
│   │           └── less/styles.less      LESS source (build separately if needed)
│   └── test/java/com/sampleproject/login/
│       └── LoginApplicationTests.java    Spring context smoke test
└── react-jquery-login/                   Original standalone UI files (reference)
```

---

## Prerequisites

| Tool | Version | Download |
|------|---------|----------|
| Java JDK | 17 or later | https://adoptium.net (Eclipse Temurin) |

Maven is **not** required — the included `mvnw.cmd` downloads it automatically on first run.

### Quick install (Windows, winget)

```powershell
winget install EclipseAdoptium.Temurin.17.JDK
```

After install, open a **new** terminal (so `JAVA_HOME` is picked up) and verify:

```powershell
java -version
```

---

## Run the app

```powershell
cd c:\Users\Ishwar\Workspace\sampleproject\copilot-sample-project
.\mvnw.cmd spring-boot:run
```

Then open **http://localhost:8080** in your browser.

## Build a runnable JAR

```powershell
.\mvnw.cmd package
java -jar target\react-jquery-login-0.0.1-SNAPSHOT.jar
```

## Run tests

```powershell
.\mvnw.cmd test
```

---

## What the app does

- Spring Boot's built-in static resource handler serves everything under `src/main/resources/static/` automatically — no extra controller needed.
- The login page uses React (UMD CDN) for the form component and jQuery for small UX touches (forgot-password message bar, keyboard shortcuts).
- Form validation runs client-side in the React component.
- A Java login API is available at `POST /api/login` and validates users from an H2-backed repository.
- A forgot-password API is available at `POST /api/forgot-password` and stores a reset token on the matched user record.

## Login and forgot-password services

- Endpoint: `POST /api/login`
- Content type: `application/json`
- Seeded repository user: `demo@sample.com`
- Seeded repository password: `spring123`

Example request:

```json
{
	"username": "demo@sample.com",
	"password": "spring123"
}
```

Forgot-password request:

```json
{
	"identifier": "demo@sample.com"
}
```

The application uses an in-memory H2 database and seeds the default user at startup.

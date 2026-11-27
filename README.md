# Room Reservation Application

## Application Screenshots

### Home Page
![Home Page](./screenshots/home.png)

### Room Management

**Admin Page**

![Admin Page](./screenshots/admin_page.png)

**Client Page**

![Client Page](./screenshots/client_page.png)

### Room Reservation
![Room Reservation](./screenshots/res.png)

### User Registration
![User Registration](./screenshots/reservation.png)

---

## 1. Project Overview

The **Room Reservation Application** is a Java-based web application designed to support room management and reservation workflows.

The application provides functionality for managing room information, handling reservation requests, and organizing access to reservation-related services.

The project is built using Java and Spring Boot and is organized into multiple service modules. Each module has a specific responsibility within the overall application architecture, including room management, reservation management, configuration, request routing, and reservation overlap handling.

The `demo` module provides a web application that can be launched independently for local testing.

## 2. Features

- **Room Management:** Manage room information and room-related operations.
- **Room Reservations:** Support room reservation workflows.
- **User Registration:** Includes signup and user-related functionality.
- **Reservation Access:** Provides separate functionality for reservation-related access.
- **Configuration Service:** Handles application configuration.
- **Request Routing:** Includes an edge service for routing requests between application services.
- **Overlap Engine:** Provides separate functionality for reservation overlap-related logic.
- **Database Support:** Supports an H2 in-memory database for the demo application.
- **Web Interface:** Uses HTML templates and Thymeleaf for the user-facing interface.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Java 17 | Programming language |
| Spring Boot 3 | Application framework |
| Maven | Dependency management and build tool |
| H2 Database | In-memory database |
| Thymeleaf | Server-side HTML templates |
| HTML | Web page structure |
| CSS | Web page styling |
| JavaScript | Client-side functionality |
| Git and GitHub | Version control and repository hosting |

## 4. Project Structure

The repository contains the following project structure:

```text
Room-Reservation-Application/
│
├── README.md
├── screenshots/
│   ├── home.png
│   ├── admin_page.png
│   ├── client_page.png
│   ├── res.png
│   └── reservation.png
│
├── .vscode/
│
└── room-reservation-sprint2/
    │
    ├── config-service/
    ├── edge-service/
    ├── event-processor/
    ├── overlap-engine/
    ├── reservation-access/
    ├── reservation-manager/
    ├── room-access/
    ├── room-manager/
    │
    └── demo/
        ├── src/
        ├── pom.xml
        └── mvnw
```

### Module Descriptions

- **config-service:** Responsible for application configuration.
- **edge-service:** Handles request routing between services.
- **event-processor:** Handles event-related processing.
- **overlap-engine:** Supports reservation overlap-related logic.
- **reservation-access:** Handles reservation access functionality.
- **reservation-manager:** Responsible for reservation management.
- **room-access:** Handles room access functionality.
- **room-manager:** Responsible for room management.
- **demo:** Contains the Spring Boot web application used for local execution and testing.

## 5. Prerequisites

Before running the application, make sure you have installed:

- Java Development Kit (JDK) 17
- Git
- Visual Studio Code or another Java IDE
- A terminal such as macOS Terminal

The demo module includes a Maven Wrapper, so a separate Maven installation is not required to run it.

### Verify Java Installation

Open your terminal and execute:

```bash
java -version
```

Make sure your installed Java version is 17.

## 6. Getting Started

Follow these steps to download and run the application locally.

### Step 1: Clone the Repository

```bash
git clone https://github.com/susan-noorzai/Room-Reservation-Application.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Room-Reservation-Application/room-reservation-sprint2
```

### Step 3: Navigate to the Demo Module

```bash
cd demo
```

### Step 4: Start the Application

Run the following command:

```bash
./mvnw spring-boot:run -Dmaven.test.skip=true
```

If the Maven Wrapper does not have execute permission on macOS or Linux, run:

```bash
chmod +x mvnw
```

Then start the application:

```bash
./mvnw spring-boot:run -Dmaven.test.skip=true
```

Wait until Spring Boot displays a successful application startup message in the terminal.

**Note:** The test compilation currently reports missing methods in `RoomsServiceCircuitBreakerTest.java`. The command above skips test compilation so that you can run the application independently.

### Step 5: Open the Application

Once the application starts successfully, open your web browser and visit:

**Application URL:**

http://localhost:8081

The demo application uses port 8081 and is configured to support an H2 in-memory database.

## 7. Database Access

The demo application uses an H2 in-memory database.

If the H2 database console is enabled in the application configuration, it can be accessed at:

http://localhost:8081/h2-console

Use the JDBC URL and connection settings specified in the application's configuration files.

The exact database connection details depend on the active application configuration.

## 8. Running Tests

To run tests for an individual module, navigate to that module's directory and execute the appropriate Maven command.

For example, to test the demo module:

```bash
cd room-reservation-sprint2/demo
./mvnw test
```

To test another Maven module, navigate to its directory and run:

```bash
mvn test
```

**Note:** The current demo test compilation has errors because some methods referenced by `RoomsServiceCircuitBreakerTest.java` are not present in the corresponding application classes. These issues need to be resolved before all tests can run successfully.

## 9. Running Other Services

The repository also contains separate modules for configuration, request routing, room management, reservation management, access control, event processing, and overlap handling.

To run an individual service:

1. Navigate to the service directory.
2. Check its `pom.xml` file.
3. Review its application configuration.
4. Verify its configured port and dependencies.
5. Start the service using its appropriate Maven command.

For a Spring Boot service, the typical command is:

```bash
mvn spring-boot:run
```

The complete multi-service application may require multiple services to be running and correctly configured. Service startup order, ports, and dependencies should be checked in the individual module configurations.

## 10. Troubleshooting

### Java Version Issues

Check your Java version:

```bash
java -version
```

Make sure Java 17 is installed and configured correctly.

### Maven Wrapper Command Not Found

Make sure you are inside the `demo` directory:

```bash
cd ~/Room-Reservation-Application/room-reservation-sprint2/demo
```

Then execute:

```bash
./mvnw spring-boot:run -Dmaven.test.skip=true
```

### Port 8081 Already in Use

If another application is using port 8081, stop that application or configure the Spring Boot application to use another available port.

### Application Starts but a Feature Does Not Work

Check the following:

- Application logs in the terminal.
- Active Spring Boot profile.
- Database configuration.
- Required dependent services.
- Application configuration files.

## 11. Author

**Susan Noorzai**

## 12. Repository

GitHub Repository:

https://github.com/susan-noorzai/Room-Reservation-Application.git

---

This project is intended for educational and demonstration purposes.

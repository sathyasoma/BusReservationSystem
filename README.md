# 🚌 Bus Reservation System

A Bus Reservation System developed using **Java and Spring Boot** to manage bus information and reservation-related operations through a structured backend application.

## 📌 Project Overview

The Bus Reservation System is designed to simplify bus reservation management by providing functionalities for managing bus details, passenger information, and booking operations.

The application follows a layered architecture to separate business logic, data access, and application components.

## 🚀 Features

- Manage bus information
- Add, update, view, and delete bus details
- Manage passenger information
- Handle bus reservation operations
- Retrieve available bus details
- Organize application logic using layered architecture

*Keep only the features implemented in your project.*

## 🛠️ Technologies Used

- Java
- Spring Boot
- Spring Framework
- Maven
- MySQL / Database used in the project
- REST APIs (if implemented)
- Spring Data JPA / Hibernate (if implemented)

## 🏗️ Application Architecture

The application follows a layered architecture:

```text
Client
  |
Controller Layer
  |
Service Layer
  |
Repository / DAO Layer
  |
Database
```

### Layer Responsibilities

| Layer | Responsibility |
|---|---|
| Controller | Handles incoming requests |
| Service | Contains business logic |
| Repository / DAO | Handles database operations |
| Model / Entity | Represents application data |
| Database | Stores application information |

## 📂 Project Structure

```text
BusReservationSystem/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── busreservation/
│   │   │           ├── controller/
│   │   │           ├── service/
│   │   │           ├── repository/
│   │   │           ├── model/
│   │   │           └── BusReservationApplication.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│
├── pom.xml
└── README.md
```

*Adjust package and folder names to match your actual project.*

## ⚙️ Prerequisites

- JDK 17 or the Java version configured in the project
- Maven
- MySQL or the configured database
- Eclipse / Spring Tool Suite / IntelliJ IDEA
- Postman (if REST APIs are implemented)

## ▶️ How to Run

1. Clone the repository:

```bash
git clone https://github.com/sathyasoma/BusReservationSystem.git
```

2. Open the project in Eclipse, STS, or IntelliJ IDEA.

3. Configure database connection details in `application.properties`.

4. Build the project:

```bash
mvn clean install
```

5. Run the Spring Boot application:

```bash
mvn spring-boot:run
```

6. Access the application using the configured server port.

## 🎯 Learning Outcomes

- Understanding Spring Boot application development
- Implementing layered application architecture
- Organizing Java backend applications
- Working with database integration
- Understanding real-world reservation management workflows

## 👨‍💻 Author

**Sathya Soma**

Java Full Stack Trainer | Software Developer

GitHub: https://github.com/sathyasoma

---

⭐ If you find this project useful, feel free to explore the repository.

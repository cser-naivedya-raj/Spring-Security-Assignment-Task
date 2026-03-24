# Spring Security Assignment Task

A Spring Boot application implementing a **Product Management System** secured with **Spring Security**.

---

## 📌 Features

- User Authentication & Authorization
- Role-based Access Control (ADMIN / USER)
- Secure REST APIs for Product CRUD operations
- Spring Security configuration with login/logout support

---

## 🛠️ Tech Stack

- Java
- Spring Boot
- Spring Security
- Spring Data JPA
- MySQL Database
- Maven

---

## 🚀 Getting Started

### Prerequisites

- Java 17+
- Maven
- MySQL (or use embedded H2)

### Run the Application

```bash
# Clone the repository
git clone https://github.com/cser-naivedya-raj/Spring-Security-Assignment-Task.git

# Navigate to the project
cd Spring-Security-Assignment-Task/product-management-system

# Build and run
mvn spring-boot:run
```

The app will start at `http://localhost:8080`

---

## 📂 Project Structure

```
product-management-system/
├── src/
│   ├── main/
│   │   ├── java/        # Controllers, Services, Repositories, Security Config
│   │   └── resources/   # application.properties
│   └── test/
└── pom.xml
```

---

## 🔐 Default Roles

| Role  | Access                        |
|-------|-------------------------------|
| ADMIN | Full access (CRUD)            |
| USER  | Read-only access              |

---

## 📄 License

This project is for educational/assignment purposes.

# 🎓 EduTrack

## Classroom & Student Management Portal

EduTrack is a Spring Boot backend application designed for classroom and student management. The project provides RESTful APIs for managing batch and course-related data using MongoDB as the database.

This project demonstrates backend development concepts such as REST API creation, layered architecture, database integration, and CRUD operations using Spring Boot.

---

# 🚀 Features

* CRUD operations for batch management
* RESTful API development using Spring Boot
* MongoDB database integration
* Layered architecture implementation
* Exception handling and validation
* Tested using Postman

---

# 🏗️ Architecture

```text id="q8w3kn"
Client / Postman
        ↓
    Controller
        ↓
      Service
        ↓
    Repository
        ↓
     MongoDB
```

---

# 🛠️ Tech Stack

* Java
* Spring Boot
* MongoDB
* Maven
* Postman

---

# 📂 Project Structure

```text id="c7n2vp"
src/main/java
│
├── controller
├── service
├── repository
├── entity
└── main application class
```

---

# ⚙️ Setup & Installation

## 1️⃣ Clone Repository

```bash id="r4m7xy"
git clone <repository-url>
```

---

## 2️⃣ Configure MongoDB

Update `application.properties`

```properties id="n6k3da"
spring.data.mongodb.uri=mongodb://localhost:27017/edutrack
```

---

## 3️⃣ Build Project

```bash id="j5v1pe"
mvn clean install
```

---

## 4️⃣ Run Application

```bash id="x9p2lo"
mvn spring-boot:run
```

---

# 📡 API Endpoints

| Method | Endpoint                 | Description                     |
| ------ | ------------------------ | ------------------------------- |
| POST   | `/addbatchentry`         | Add new batch                   |
| GET    | `/getbatchentries`       | Get all batch entries           |
| PUT    | `/updatebatchentry/{id}` | Update batch entry              |
| DELETE | `/deletebatchentry/{id}` | Delete batch entry              |
| GET    | `/health`                | Health check endpoint (planned) |

---

# 🧠 Concepts Covered

* REST API Development
* Spring Boot Architecture
* Dependency Injection
* MongoDB Integration
* CRUD Operations
* Layered Architecture
* Backend Development

---

# 🎯 Learning Outcomes

* Hands-on experience with Spring Boot
* Understanding RESTful web services
* Integration with MongoDB database
* Building scalable backend applications
* API testing using Postman

---

# 📌 Future Improvements

* JWT Authentication & Authorization
* Swagger API Documentation
* Docker Deployment
* Role-based access control
* Pagination & Filtering
* Global Exception Handling
* Frontend Integration

---

# 👨‍💻 Author

Satyajeet Ghule

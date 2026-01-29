

🎓 EduTrack

**Classroom & Student Management Portal**

EduTrack is a Spring Boot backend application for institute management.
It provides RESTful APIs to manage batch/course data using MongoDB for persistence.

---

🚀 Features

* CRUD operations for batch entries
* Spring Boot REST APIs
* MongoDB integration
* Layered architecture (Controller, Service, Repository, Entity)
* Tested using Postman

---

🏗️ Architecture

```
Client / Postman → Controller → Service → Repository → MongoDB
```

---

🛠️ Tech Stack

* Java
* Spring Boot
* MongoDB
* Maven
* Postman

---

⚙️ Setup & Run

1. Configure MongoDB in `application.properties`
2. Run the project:

   ```bash
   mvn clean install
   mvn spring-boot:run
   ```

---

📡 API Endpoints

* POST `/addbatchentry`
* GET `/getbatchentries`
* PUT `/updatebatchentry/{id}`
* DELETE `/deletebatchentry/{id}`
* GET `/health` (planned)

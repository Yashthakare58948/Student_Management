# 🎓 Student Management System

A full-stack Student Management System developed using **Spring Boot**, **Spring Data JPA**, **MySQL**, **Maven**, **HTML**, **CSS**, and **JavaScript**. The application provides a simple and efficient way to manage student records through a user-friendly web interface.

---

## 🚀 Features

* ➕ Add New Students
* 📋 View Student Records
* ✏️ Update Student Information
* 🗑️ Delete Students
* 🔍 Search Student Data
* 💾 MySQL Database Integration
* 🌐 RESTful API Architecture
* 📱 Responsive User Interface
* ⚡ Fast and Lightweight Spring Boot Backend

---

## 🛠️ Tech Stack

### Backend

* Java
* Spring Boot
* Spring Data JPA
* Hibernate
* Maven

### Frontend

* HTML5
* CSS3
* JavaScript

### Database

* MySQL

### Tools

* VS Code
* Git & GitHub
* Postman

---

## 📂 Project Structure

```text
student-management-system/
│
├── src/main/java
│   ├── controller
│   ├── service
│   ├── repository
│   ├── entity
│   └── StudentManagementApplication.java
│
├── src/main/resources
│   ├── static
│   ├── templates
│   └── application.properties
│
├── pom.xml
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/student-management-system.git
cd student-management-system
```

### 2. Configure MySQL

Create a database:

```sql
CREATE DATABASE student_db;
```

Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_db
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD
```

### 3. Build Project

```bash
mvn clean install
```

### 4. Run Application

```bash
mvn spring-boot:run
```

---

## 🌐 Access Application

Open your browser:

```text
http://localhost:8080
```

API Endpoint:

```text
http://localhost:8080/api/students
```

---

## 📸 Screenshots

Add screenshots of:

* Home Page
* Add Student Form
* Student List
* Database Records

---

## 📊 Database Schema

### Students Table

| Column     | Type    |
| ---------- | ------- |
| id         | BIGINT  |
| first_name | VARCHAR |
| last_name  | VARCHAR |
| email      | VARCHAR |
| age        | INT     |
| course     | VARCHAR |

---

## 🔮 Future Enhancements

* User Authentication & Authorization
* JWT Security
* Pagination & Sorting
* Export Data to Excel/PDF
* Dashboard & Analytics
* Docker Deployment
* Cloud Deployment (AWS/Azure)

---

## 👨‍💻 Author

**Yash Thakare**

* GitHub: https://github.com/yashthakare58948
* LinkedIn: https://www.linkedin.com/in/yash-thakare-89a688357/

---

## ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub.

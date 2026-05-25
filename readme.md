# BookNest 📚

BookNest is a full-stack **Bookstore Management System** developed using **Java**, **Spring Boot**, **Spring MVC**, and **MySQL**.
The application provides a complete platform for managing books, customers, and bookstore operations through a clean and scalable web-based architecture.

This project was developed to strengthen practical knowledge in:

- Core Java
- Spring Boot
- RESTful APIs
- MVC Architecture
- Database Management
- Backend Development
- Full-Stack Web Application Development

---

# 🚀 Features

- Add, update, and delete books
- View available books
- Manage bookstore inventory
- Search and manage book records
- Responsive user interface
- Database integration using MySQL
- RESTful backend services
- Layered Spring Boot architecture
- CRUD operations implementation

---

# 🛠️ Technologies Used

| Technology      | Purpose                      |
| --------------- | ---------------------------- |
| Java            | Core Programming Language    |
| Spring Boot     | Backend Framework            |
| Spring MVC      | Web Application Architecture |
| Spring Data JPA | Database Operations          |
| MySQL           | Database Management          |
| Hibernate       | ORM Framework                |
| Thymeleaf       | Frontend Template Engine     |
| Maven           | Dependency Management        |
| Git & GitHub    | Version Control              |

---

# 📂 Project Structure

```bash id="uljlwm"
BookNest/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── bookstore/
│   │   │           ├── controller/
│   │   │           ├── entity/
│   │   │           ├── repository/
│   │   │           ├── service/
│   │   │           └── BookNestApplication.java
│   │   │
│   │   ├── resources/
│   │   │   ├── templates/
│   │   │   ├── static/
│   │   │   └── application.properties
│
├── pom.xml
├── README.md
└── .gitignore
```

---

# ⚙️ Application Workflow

1. Users can add new books to the system.
2. Book details are stored in the MySQL database.
3. Users can view, update, search, and delete books.
4. Spring Boot handles backend services and routing.
5. The frontend communicates seamlessly with backend APIs.

---

# 🔌 Backend & Database Integration

The project uses:

- Spring Boot for backend development
- Spring Data JPA for database operations
- Hibernate for ORM mapping
- MySQL for persistent data storage

Example Entity:

```java id="7ubcxf"
@Entity
public class Book {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private int id;

    private String name;
    private String author;
    private double price;
}
```

---

# ▶️ Getting Started

## Prerequisites

Before running the project, ensure you have:

- Java JDK 8 or above
- MySQL Server
- Maven
- IntelliJ IDEA / Eclipse / VS Code

---

# 📥 Clone the Repository

```bash id="x3xv8q"
git clone https://github.com/SowmyaKurapati26/BookNest.git
```

---

# 🗄️ Configure Database

## Step 1: Create Database

```sql id="v1bqim"
CREATE DATABASE booknest;
```

---

## Step 2: Configure MySQL Credentials

Update database configuration inside:

```bash id="dxr8eb"
src/main/resources/application.properties
```

Example:

```properties id="vrmhls"
spring.datasource.url=jdbc:mysql://localhost:3306/booknest
spring.datasource.username=root
spring.datasource.password=your_password
```

---

# ▶️ Run the Application

## Using Maven

```bash id="kghpiy"
mvn spring-boot:run
```

---

## Or Run Main Class

Execute:

```bash id="91n2s9"
BookNestApplication.java
```

---

# 🌐 Access the Application

Open your browser and visit:

```bash id="2d6ubd"
http://localhost:8080
```

---

# 🖥️ Application Modules

## 📚 Book Management

- Add books
- Update book details
- Delete books
- View all books

## 🔍 Search & Inventory

- Search available books
- Manage inventory records

## 🗄️ Database Management

- Persistent data storage
- CRUD operations using JPA

---

# 📚 Learning Outcomes

Through this project, I gained hands-on experience in:

- Core Java concepts
- Spring Boot development
- MVC architecture
- RESTful APIs
- Database connectivity using MySQL
- Hibernate & JPA
- Backend service development
- Full-stack application workflow
- Git and version control

---

# 🌟 Project Highlights

- Full-stack Java web application
- Strong implementation of Spring Boot concepts
- Clean layered architecture
- Database integration using MySQL & JPA
- Real-world CRUD application
- Beginner-to-intermediate backend project
- Resume-friendly Java project for Software Engineering roles

---

# 📈 Future Enhancements

- User authentication & authorization
- Shopping cart functionality
- Payment gateway integration
- JWT security
- Admin dashboard
- Book categories & filters
- REST API documentation using Swagger
- Cloud deployment

---

# 🤝 Contributing

Contributions and suggestions are welcome.

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push to GitHub
5. Open a Pull Request

---

# 📄 License

This project is licensed under the MIT License.

---

# 👩‍💻 Developer

Developed by **Sowmya Kurapati**

If you found this project useful, feel free to give it a ⭐ on GitHub.

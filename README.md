# Student Management REST API (Spring Boot)

This is the project I built during the UCS067 lab. It is a small REST API for managing students and the courses they are enrolled in. I started with a simple "Hello" endpoint and kept adding features experiment by experiment: CRUD operations, a MySQL database, search, pagination, a student–course relationship, validation, testing and finally basic authentication with Spring Security.

This repo covers Experiments 1 to 9. Experiments 10 and 11 (deployment with Docker) were not part of what we had to submit, so they are not included here.

**Name:** ____________  
**Roll No.:** ____________  
**Branch:** ____________

---

## Tech stack

- Java (JDK 17 or above)
- Spring Boot (Spring Web MVC, Spring Data JPA, Validation, Security, DevTools)
- MySQL 8
- Maven
- IntelliJ IDEA
- cURL (for testing the APIs from Command Prompt)
- JUnit + MockMvc (for automated tests)

## Project structure

```
student-management
├── pom.xml
└── src
    ├── main
    │   ├── java/com/example/ucs067/studentmanagement
    │   │   ├── StudentManagementApplication.java
    │   │   ├── HelloController.java
    │   │   ├── Student.java
    │   │   ├── Course.java
    │   │   ├── repository
    │   │   │   ├── StudentRepository.java
    │   │   │   └── CourseRepository.java
    │   │   ├── exception
    │   │   │   └── GlobalExceptionHandler.java
    │   │   └── config
    │   │       └── SecurityConfig.java
    │   └── resources
    │       └── application.properties
    └── test
        └── java/com/example/ucs067/studentmanagement
            └── StudentManagementApplicationTests.java
```

---

## What I did in each experiment

### Experiment 1 & 2 – Setup and first API
Installed the JDK, IntelliJ IDEA and Maven, then created the Spring Boot project (`student-management`) using Spring Initializr. Wrote `HelloController` with a `/hello` endpoint that returns `Hello, Spring Boot!` and a `/student` endpoint that returns one sample student as JSON. I also changed the server port to **8081** in `application.properties`.

### Experiment 3 – CRUD with an in-memory list
Before adding a database, I stored students in an `ArrayList` inside the controller (Rahul, Priya and Amit as sample data). Added a default constructor and setters to `Student` so Spring can convert incoming JSON into a `Student` object. Then I wrote the GET, POST, PUT and DELETE endpoints. If a student id doesn't exist, the API returns `404 Not Found` using `ResponseEntity`.

The catch here was that the data disappears every time the app restarts, which is why the next experiment moves it to MySQL.

### Experiment 4 – Connecting to MySQL with JPA
Created a database called `studentdb` in MySQL and added the `spring-boot-starter-data-jpa` and `mysql-connector-j` dependencies. Marked `Student` as an `@Entity` mapped to the `students` table, and created `StudentRepository` which extends `JpaRepository<Student, Integer>`. After that the controller used `findAll()`, `findById()`, `save()` and `deleteById()` instead of the ArrayList, so I didn't have to write any SQL myself. With `ddl-auto=update`, Hibernate created the table automatically.

### Experiment 5 – Derived queries, pagination and sorting
Added derived query methods to the repository:

```java
List<Student> findByName(String name);
List<Student> findByNameContaining(String keyword);
List<Student> findByEmail(String email);
```

Spring generates the query just from the method name, which was honestly the most surprising part for me. I also added a paginated endpoint using `Pageable` (`/students/page?page=0&size=2`) and a sorted list using `Sort.by("name")`.

### Experiment 6 – One-to-many relationship (Student → Courses)
Created a `Course` entity (id, courseName, credits) and `CourseRepository`. One student can have many courses, so I used `@OneToMany(mappedBy = "student", cascade = CascadeType.ALL, orphanRemoval = true)` in `Student` and `@ManyToOne` in `Course` (the Course table holds the foreign key). Added an endpoint to add a course to a student and another to list all courses.

At first, fetching a student gave an endless nested JSON (student → course → student → ...). I fixed it with `@JsonManagedReference` on the student side and `@JsonBackReference` on the course side.

### Experiment 7 – Validation and exception handling
Added `spring-boot-starter-validation` and put constraints on the `Student` fields: `@NotBlank` for name and email, `@Email` for the email format and `@Positive` for the id. Used `@Valid` on the request body in the POST and PUT methods.

Then I created `GlobalExceptionHandler` with `@RestControllerAdvice`. It catches `MethodArgumentNotValidException` and returns `400 Bad Request` with a simple map of field → error message, instead of a long stack trace.

### Experiment 8 – Testing the API (cURL + JUnit)
Tested every endpoint from Command Prompt using cURL and checked the status codes (200, 201, 400, 404). I also checked the `students` table in MySQL after each request to confirm the data was really added, updated or deleted.

One problem came up here: the `id` column in MySQL wasn't `AUTO_INCREMENT`, so adding a student without an id failed. I fixed it once with `ALTER TABLE` (drop the course foreign key, make `id` auto increment, add the foreign key back) and used `@GeneratedValue(strategy = GenerationType.IDENTITY)`.

For automated testing I wrote tests in `StudentManagementApplicationTests` using `@SpringBootTest` and `MockMvc`:
- `contextLoads()` – the application starts properly
- `helloEndpointReturnsMessage()` – `/hello` returns 200 and the message
- `invalidStudentDataReturnsBadRequest()` – invalid student data returns 400

### Experiment 9 – Basic authentication with Spring Security
Added `spring-boot-starter-security`. Right after adding it, every endpoint started asking for a login, with a random password printed in the console. I set a fixed username and password in `application.properties`, then wrote a `SecurityConfig` class with a `SecurityFilterChain` bean:
- `GET /hello` is public (`permitAll`)
- everything else needs authentication
- HTTP Basic authentication is enabled and CSRF is disabled (fine here because it's a stateless REST API tested with cURL, not a browser app using cookies)

---

## How to run the project

**1. Clone the repo**
```bash
git clone https://github.com/<your-username>/student-management.git
cd student-management
```

**2. Create the database**
```sql
mysql -u root -p
CREATE DATABASE studentdb;
```

**3. Update `src/main/resources/application.properties`**
```properties
server.port=8081
spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.security.user.name=admin
spring.security.user.password=admin123
```
Put your own MySQL password there. The admin/admin123 login is only for running it locally.

**4. Run the application**

Open the project in IntelliJ and run `StudentManagementApplication.java`, or from the terminal:
```bash
mvnw spring-boot:run
```
The app starts on `http://localhost:8081`.

**5. Run the tests**
```bash
mvnw test
```

---

## API endpoints

All endpoints except `/hello` need the login (admin / admin123).

| Method | Endpoint | What it does |
|--------|----------|--------------|
| GET | `/hello` | Test message (public) |
| GET | `/students` | Get all students |
| GET | `/students/{id}` | Get one student (404 if not found) |
| POST | `/students` | Add a new student |
| PUT | `/students/{id}` | Update a student |
| DELETE | `/students/{id}` | Delete a student |
| GET | `/students/search/name/{name}` | Search by exact name |
| GET | `/students/search/name/contains/{keyword}` | Search names containing a keyword |
| GET | `/students/search/email/{email}` | Search by email |
| GET | `/students/page?page=0&size=2` | Paginated list |
| GET | `/students/sort/name` | Students sorted by name |
| POST | `/students/{studentId}/courses` | Add a course to a student |
| GET | `/courses` | Get all courses |

### Some cURL commands I used (Windows CMD)

```bash
curl -i http://localhost:8081/hello

curl -i -u admin:admin123 http://localhost:8081/students

curl -i -u admin:admin123 -X POST http://localhost:8081/students -H "Content-Type: application/json" -d "{\"name\":\"Karan Verma\",\"email\":\"karan@example.com\"}"

curl -i -u admin:admin123 -X PUT http://localhost:8081/students/11 -H "Content-Type: application/json" -d "{\"name\":\"Karan Sharma\",\"email\":\"karan.sharma@example.com\"}"

curl -i -u admin:admin123 -X DELETE http://localhost:8081/students/11

curl -i -u admin:admin123 -X POST http://localhost:8081/students/1/courses -H "Content-Type: application/json" -d "{\"courseName\":\"Enterprise Java\",\"credits\":4}"
```

Invalid data (empty name, wrong email) gives a 400 response like this:
```json
{
  "name": "Student name is required",
  "email": "Please provide a valid email address"
}
```

Calling `/students` without the login, or with the wrong password, gives `401 Unauthorized`.

---

## Key concepts I learned

- **REST basics**: mapping HTTP methods (GET, POST, PUT, DELETE) to CRUD operations, path variables, request bodies and returning proper status codes with `ResponseEntity`.
- **Spring Boot annotations**: `@RestController`, `@GetMapping`, `@PostMapping`, `@PathVariable`, `@RequestBody` and so on.
- **JPA and Hibernate**: turning a Java class into a table with `@Entity`, `@Id` and `@GeneratedValue`, and letting `JpaRepository` handle the basic database work.
- **Derived query methods**: writing `findByNameContaining` instead of an actual SQL query.
- **Pagination and sorting** with `Pageable`, `Page` and `Sort`.
- **Entity relationships**: `@OneToMany` / `@ManyToOne`, cascade, orphan removal, and avoiding infinite JSON recursion.
- **Validation**: Bean Validation annotations with `@Valid`, plus one central place to handle errors with `@RestControllerAdvice`.
- **Testing**: manual API testing with cURL and automated tests with JUnit and MockMvc.
- **Security**: how Spring Security protects endpoints by default, HTTP Basic authentication, public vs protected endpoints, and when disabling CSRF is okay.

## Learning outcomes

After finishing these experiments I can:
- build a REST API in Spring Boot from scratch and connect it to MySQL
- explain what each layer does (controller, entity, repository)
- add search, pagination and sorting without writing SQL
- model a one-to-many relationship between two tables
- validate user input and send back clean error messages
- test APIs with cURL and write basic automated tests
- secure an API with Spring Security

Things I'd like to add later: separate service and DTO classes, password storage with BCrypt instead of a plain-text password in the properties file, and role-based access (for example admin vs normal user).

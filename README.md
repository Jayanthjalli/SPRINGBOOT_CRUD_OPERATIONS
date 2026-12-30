# 💰SpendWise-Smart-Expense-Tracker – Spring Boot CRUD REST API

## 📌 Project Overview

The **Expense Tracker** is a Java-based REST API application developed using Spring Boot that helps manage and track daily expenses.

The application allows users to create, retrieve, update, and delete expense records. It also provides functionality to retrieve expenses based on their category.

The project follows a layered architecture consisting of Controller, Service, Repository, and Model layers.

It uses Spring Data JPA for database operations and MySQL for storing expense information.

The main objective of this project is to understand Spring Boot REST API development, CRUD operations, database integration, and layered application architecture.

## 🎯 Project Objectives

- Develop RESTful APIs using Spring Boot.
- Implement complete CRUD operations.
- Understand Spring Data JPA.
- Integrate Spring Boot with MySQL.
- Implement layered architecture.
- Perform database operations using JpaRepository.
- Retrieve expense records based on ID and category.
- Understand HTTP methods and REST API endpoints.
- Test REST APIs using Postman.

## ✨ Key Features

### 1. Create Expense
- Add new expense records.
- Store expense title and description.
- Maintain expense amount.
- Specify expense category.
- Store payment mode.
- Record expense date.
- Maintain merchant name and location.
- Automatically generate expense ID.

### 2. View All Expenses
- Retrieve all available expense records.
- Display complete expense information.
- Fetch records from the MySQL database.

### 3. View Expense by ID
- Retrieve a specific expense using its unique ID.
- Fetch individual expense information.

### 4. View Expenses by Category
- Retrieve expenses belonging to a particular category.
- Filter expense records using Spring Data JPA derived query methods.

### 5. Update Expense
- Update existing expense information.
- Modify title and description.
- Update amount and category.
- Change payment mode.
- Update expense date.
- Modify merchant name and location.

### 6. Delete Expense
- Delete an expense using its unique ID.
- Remove the corresponding database record.

### 7. REST API Integration
- RESTful endpoint development.
- JSON request and response handling.
- HTTP GET, POST, PUT, and DELETE operations.
- Cross-Origin Resource Sharing (CORS) configuration for `http://localhost:3000`.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java 25 | Programming language |
| Spring Boot 4.2.0 | Backend framework |
| Spring Web MVC | REST API development |
| Spring Data JPA | Database operations |
| Hibernate | ORM framework |
| MySQL | Relational database |
| Maven | Dependency management |
| Lombok | Java boilerplate reduction |
| JDBC | Database connectivity |
| Postman | API testing |
| Eclipse IDE | Development environment |

## 🏗️ Project Architecture

The project follows a layered architecture.

              Client / Postman
                     |
                     ▼
              ExpenseController
                     |
                     ▼
             ExpenseTrackerService
                     |
                     ▼
           ExpenseTrackerServiceImpl
                     |
                     ▼
             ExpenseTrackerRepo
                     |
                     ▼
               Spring Data JPA
                     |
                     ▼
                 Hibernate
                     |
                     ▼
                 MySQL DB


### 1. Controller Layer

**ExpenseController.java**

- Handles incoming HTTP requests.
- Defines REST API endpoints.
- Receives JSON request bodies.
- Calls service layer methods.
- Returns expense information as JSON responses.

### 2. Service Layer

**ExpenseTrackerService.java**

- Defines business operation methods.
- Provides declarations for CRUD operations.

**ExpenseTrackerServiceImpl.java**

- Implements business logic.
- Communicates with the repository.
- Handles expense creation, retrieval, updating, and deletion.

### 3. Repository Layer

**ExpenseTrackerRepo.java**

- Extends JpaRepository.
- Provides built-in CRUD operations.
- Retrieves expenses using their ID.
- Implements category-based searching using `findByCategory()`.

### 4. Model Layer

**ExpenseTracker.java**

- Represents the expense entity.
- Maps Java objects to the database table.
- Defines expense-related attributes.
- Uses JPA annotations for entity mapping.

---

## 📂 Project Structure

```text
SPRINGBOOT_CRUD_OPERATIONS/
│
├── .mvn/
│   └── wrapper/
│       └── maven-wrapper.properties
│
├── src/
│   │
│   ├── main/
│   │   │
│   │   ├── java/
│   │   │   └── com/vcube/expensetracker/
│   │   │       │
│   │   │       ├── controller/
│   │   │       │   └── ExpenseController.java
│   │   │       │
│   │   │       ├── model/
│   │   │       │   └── ExpenseTracker.java
│   │   │       │
│   │   │       ├── repo/
│   │   │       │   └── ExpenseTrackerRepo.java
│   │   │       │
│   │   │       ├── service/
│   │   │       │   ├── ExpenseTrackerService.java
│   │   │       │   └── ExpenseTrackerServiceImpl.java
│   │   │       │
│   │   │       └── ExpensetrackerApplication.java
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│       └── java/
│           └── com/vcube/expensetracker/
│               └── ExpensetrackerApplicationTests.java
│
├── mvnw
├── mvnw.cmd
└── pom.xml



## 🗄️ Database Configuration

**Database Name:** `sbdata`

**Database Type:** MySQL

**Table Name:** `expensetracker81`

### Database Table Structure

The `ExpenseTracker` entity contains the following fields:

| Column | Java Data Type | Description |
|---|---|---|
| expenseId | Long | Primary key, auto-generated |
| title | String | Expense title |
| description | String | Expense description |
| amount | BigDecimal | Expense amount |
| category | String | Expense category |
| paymentMode | String | Payment method |
| expenseDate | LocalDate | Date of expense |
| merchantName | String | Merchant or shop name |
| location | String | Expense location |

### Entity Mapping

The project uses the following JPA annotations:

- `@Entity` – Marks the class as a JPA entity.
- `@Table(name = "expensetracker81")` – Specifies the database table.
- `@Id` – Defines the primary key.
- `@GeneratedValue(strategy = GenerationType.IDENTITY)` – Automatically generates the primary key.
- `@Getter` and `@Setter` – Lombok annotations for getter and setter generation.

### Database Configuration

Database configuration is maintained in:

`src/main/resources/application.properties`

spring.application.name=expensetracker

server.port=9999

spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.datasource.url=jdbc:mysql://localhost:3306/sbdata
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true


Hibernate automatically creates or updates the entity table using `ddl-auto=update`.



# 🔗 REST API Endpoints

**Base URL:**

http://localhost:9999


| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/expense/create` | Create a new expense |
| GET | `/expense/getExpenses` | Retrieve all expenses |
| GET | `/expense/getExpense/{expenseId}` | Retrieve expense by ID |
| GET | `/expense/getExpense/cat/{category}` | Retrieve expenses by category |
| PUT | `/expense/update/{expenseId}` | Update an existing expense |
| DELETE | `/expense/del/{expenseId}` | Delete an expense |
| GET | `/expense/hello` | Check application response |

---

## 🧪 API Testing Using Postman

### 1. Create Expense

**HTTP Method:** POST

**Endpoint:**

```http
http://localhost:9999/expense/create
```

**Request Body (JSON):**

```json
{
    "title": "Grocery Shopping",
    "description": "Monthly grocery expenses",
    "amount": 2500.00,
    "category": "Food",
    "paymentMode": "UPI",
    "expenseDate": "2026-12-30",
    "merchantName": "Reliance Smart",
    "location": "Hyderabad"
}
```

**Expected Result:**

A newly created expense record with an automatically generated expense ID.

### 2. Get All Expenses

**HTTP Method:** GET

**Endpoint:**

```http
http://localhost:9999/expense/getExpenses
```

**Expected Result:**

Returns all expense records stored in the database.

### 3. Get Expense by ID

**HTTP Method:** GET

**Endpoint:**

```http
http://localhost:9999/expense/getExpense/1
```

**Expected Result:**

Returns the expense record corresponding to expense ID 1.

### 4. Get Expenses by Category

**HTTP Method:** GET

**Endpoint:**

```http
http://localhost:9999/expense/getExpense/cat/Food
```

**Expected Result:**

Returns all expense records belonging to the Food category.

### 5. Update Expense

**HTTP Method:** PUT

**Endpoint:**

```http
http://localhost:9999/expense/update/1
```

**Request Body (JSON):**

{
    "title": "Updated Grocery Shopping",
    "description": "Updated monthly grocery expenses",
    "amount": 3000.00,
    "category": "Food",
    "paymentMode": "Credit Card",
    "expenseDate": "2026-12-30",
    "merchantName": "Reliance Smart",
    "location": "Hyderabad"
}


**Expected Result:**

Updates the existing expense record and returns the updated information.

### 6. Delete Expense

**HTTP Method:** DELETE

**Endpoint:**

```http
http://localhost:9999/expense/del/1
```

**Expected Result:**

```text
Expense with ID 1 Deleted Successfully
```

### 7. Test Application

**HTTP Method:** GET

**Endpoint:**

```http
http://localhost:9999/expense/hello
```

**Expected Result:**

```text
Spring Boot is more SImple than core Java
```

---

# ⚙️ Installation and Setup

## Prerequisites

Install the following software:

- Java JDK 25
- Eclipse IDE / IntelliJ IDEA
- MySQL Server
- MySQL Workbench
- Maven
- Postman

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Import the Project

1. Open Eclipse IDE.
2. Select File → Import.
3. Choose Existing Maven Projects.
4. Browse to the project directory.
5. Select the project and click Finish.
6. Wait for Maven dependencies to download.

### Step 3: Create MySQL Database

Open MySQL Workbench and execute:

```sql
CREATE DATABASE sbdata;
```

### Step 4: Configure Database Connection

Open:

```text
src/main/resources/application.properties
```

Update your MySQL username and password.

### Step 5: Run the Spring Boot Application

Locate the main application class:

```text
ExpensetrackerApplication.java
```

Right-click and select:

```text
Run As → Java Application
```

Alternatively, execute:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

### Step 6: Test the REST APIs

Open Postman and test the endpoints using:

```text
http://localhost:9999/expense
```

---

## 📖 Important Spring Boot Concepts Used

This project demonstrates practical implementation of:

1. **Spring Boot:** Simplifies Java backend application development.
2. **Spring Web MVC:** Handles HTTP requests and REST endpoints.
3. **REST API:** Enables communication through HTTP methods.
4. **Spring Data JPA:** Simplifies database operations.
5. **Hibernate:** Maps Java objects to database tables.
6. **JpaRepository:** Provides built-in CRUD methods.
7. **Dependency Injection:** Injects required application components.
8. **@RestController:** Defines REST API controllers.
9. **@RequestMapping:** Defines the base URL for endpoints.
10. **@GetMapping:** Handles GET requests.
11. **@PostMapping:** Handles POST requests.
12. **@PutMapping:** Handles PUT requests.
13. **@DeleteMapping:** Handles DELETE requests.
14. **@PathVariable:** Extracts values from URL paths.
15. **@RequestBody:** Converts JSON request bodies into Java objects.
16. **@Entity:** Maps Java classes to database entities.
17. **@Autowired:** Injects dependencies.
18. **@Service:** Defines service-layer components.
19. **@Repository:** Defines repository components.
20. **CORS:** Allows requests from the configured frontend origin.

---

## 🚀 Future Enhancements

- Add expense summary reports.
- Implement monthly and yearly expense filtering.
- Add total expense calculation.
- Implement expense search functionality.
- Add user registration and login.
- Implement user-specific expense tracking.
- Add budget management.
- Integrate frontend using React or Angular.
- Add input validation.
- Implement global exception handling.
- Add Swagger API documentation.
- Implement pagination and sorting.
- Add unit and integration tests.

---

## 🎓 Learning Outcomes

Through this project, I gained practical knowledge of:

- Java backend development.
- Spring Boot application development.
- RESTful API creation.
- CRUD operations.
- Spring Data JPA.
- Hibernate ORM.
- MySQL database connectivity.
- Layered application architecture.
- Dependency Injection.
- Repository and Service design patterns.
- Postman API testing.
- Maven dependency management.

---

## 👨‍💻 Author

**Jayanth Jalli**

Aspiring Java Backend Developer

**Technical Skills:**

Java | Spring Boot | Spring Data JPA | Hibernate | MySQL | REST APIs | JDBC


---

## ⭐ Support

If you find this project useful, consider giving the repository a star!

**Happy Coding! 💻**

*Learn | Build | Practice | Improve*

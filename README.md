# Employee Management System 🧑‍💼
 
A simple **Employee Management System** built with **Spring Boot**, **Spring MVC**, **Thymeleaf**, and **MySQL**.
It demonstrates full **CRUD** (Create, Read, Update, Delete) operations on employee data using a clean MVC architecture.
 
---
 
## ✨ Features
 
- Add new employees
- View all employees in a table
- Update employee details
- Delete employees
- Success messages after every action (added, updated, deleted)
- MySQL integration using Spring Data JPA
- Thymeleaf-based user interface
- Automatic database and table creation on first run
- Hot reload support with Spring Boot DevTools
 
---
 
## 🧰 Tech Stack
 
| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 4.0.0, Spring MVC |
| Persistence | Spring Data JPA (Hibernate) |
| Database | MySQL |
| Frontend | Thymeleaf, HTML5, CSS3 |
| Build Tool | Maven (Maven Wrapper included) |
| Other | Lombok, Spring Boot DevTools |
 
---
 
## 📁 Project Structure
 
```text
employee-management-system/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    ├── main/
    │   ├── java/com/spring/employeemanagement/
    │   │   ├── EmployeeManagementSystemApplication.java   # Application entry point
    │   │   ├── controller/EmsController.java              # Handles web requests
    │   │   ├── entity/Employee.java                       # JPA entity
    │   │   ├── repository/EmsRepository.java              # Spring Data JPA repository
    │   │   └── service/EmsService.java                    # Service layer
    │   └── resources/
    │       ├── templates/                                 # Thymeleaf pages
    │       │   ├── main.html                              # Home page
    │       │   ├── add.html                               # Add employee form
    │       │   ├── view.html                              # Employee list
    │       │   └── edit.html                              # Edit employee form
    │       └── application.properties                     # App and database configuration
    └── test/
        └── java/com/spring/employeemanagement/            # Tests
```
 
---
 
## 🗃️ Employee Data Model
 
| Field | Type | Description |
|---|---|---|
| `id` | Integer | Auto-generated primary key |
| `name` | String | Employee name |
| `email` | String | Email address |
| `doj` | LocalDate | Date of joining |
| `mobile` | Long | Mobile number |
 
---
 
## 🌐 Application Routes
 
| Method | URL | Description |
|---|---|---|
| GET | `/` or `/main` | Home page |
| GET | `/add` | Show the add employee form |
| POST | `/add` | Save a new employee |
| GET | `/manage` | List all employees |
| GET | `/edit/{id}` | Show the edit form for an employee |
| POST | `/update` | Save the edited employee |
| GET | `/delete/{id}` | Delete an employee |
 
---
 
## ✅ Prerequisites
 
Make sure you have the following installed:
 
- **JDK 17** or higher: check with `java -version`
- **MySQL Server** running on port `3306`
- **Git**
- Maven is optional, since the project includes the Maven Wrapper
 
---
 
## 🚀 Getting Started
 
### 1. Clone the repository
 
```bash
git clone https://github.com/<your-username>/employee-management-system.git
cd employee-management-system
```
 
### 2. Configure the database
 
Open `src/main/resources/application.properties` and update the credentials if needed:
 
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/employee-management-db?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=root
```
 
> The database `employee-management-db` and the `employee` table are created automatically on the first run.
> Change the username and password to match your own MySQL setup.
 
### 3. Build the project
 
```bash
# Linux / macOS
./mvnw clean install
 
# Windows
mvnw.cmd clean install
```
 
> The tests need MySQL to be running. To skip them, add `-DskipTests`.
 
### 4. Run the application
 
```bash
# Linux / macOS
./mvnw spring-boot:run
 
# Windows
mvnw.cmd spring-boot:run
```
 
### 5. Open in the browser
 
```
http://localhost:2025
```
 
---
 
## 🖥️ How to Use
 
1. Open the home page and click **Add Employee**.
2. Fill in the name, email, date of joining, and mobile number, then click **Add**.
3. Click **Manage Employees** to see all records.
4. Use **Edit** to change a record, or **Delete** to remove it.
 
---
 
## 📸 Screenshots
 
<!-- Add your own screenshots here, for example:
![Home Page](screenshots/home.png)
![Manage Employees](screenshots/manage.png)
-->
 
---
 
## 🛠️ Troubleshooting
 
| Problem | Solution |
|---|---|
| `Communications link failure` | MySQL is not running. Start the MySQL service. |
| `Access denied for user 'root'` | Wrong username or password in `application.properties`. |
| `invalid target release: 17` | Your JDK is older than 17. Install JDK 17 or higher. |
| `Port 2025 already in use` | Change `server.port` in `application.properties`. |
| `Permission denied: ./mvnw` | Run `chmod +x mvnw` (Linux/macOS). |
 
---
 
## 🔮 Future Improvements
 
- Input validation for the forms
- Delete confirmation prompt
- Search and pagination for the employee list
- Better error handling for missing records
- Spring Security for login and roles
- Use environment variables for database credentials
 
---
**Your Name**
GitHub: [@your-username](https://github.com/your-username)
 

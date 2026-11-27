
# Student Management System – Java Swing & JDBC

A Student Management System developed using Java, Swing and JDBC to manage student records through a desktop application.

The application provides a graphical interface to perform CRUD operations on student records. The project follows a layered architecture, separating the GUI, Service, DAO and Model layers.

## Features

- Add new student records.
- Search for a student using Student ID.
- Update existing student details.
- Delete student records.
- Clear input fields.
- Handle invalid inputs and display appropriate messages.

## Student Details

The application manages the following student information:

- Student ID
- Name
- Age
- Course
- Percentage

## Technologies Used

- **Programming Language:** Java
- **GUI:** Java Swing
- **Database:** MySQL
- **Database Connectivity:** JDBC
- **IDE:** Eclipse IDE
- **Version Control:** Git and GitHub

## Database Configuration

MySQL is used to store student records, and JDBC is used to establish the connection between the Java application and the database.

### Database Setup

**1. Create the database**

```sql
CREATE DATABASE student_management;
```

**2. Select the database**

```sql
USE student_management;
```

**3. Create the student table**

Create the table based on the fields defined in the `Student` model class. Make sure the column names and data types match the model class and SQL queries implemented in the DAO layer.

For example, if the Student model contains `id`, `name`, `age`, `course` and `percentage`, use:

```sql
CREATE TABLE student (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    course VARCHAR(100),
    percentage DOUBLE
);
```

**4. Configure database connectivity**

Configure the following details in your database connection class:

- Database URL
- MySQL username
- MySQL password

**5. Add the MySQL JDBC driver**

Make sure the MySQL Connector/J driver is available in the project.

## Project Structure

- **src**
  - **gui**
    - StudentManagementGUi.java
  - **model**
    - Student.java
  - **service**
    - StudentService.java
  - **dao**
    - StudentDAO.java

## Application Workflow

1. The user interacts with the application through the Swing GUI.
2. The GUI passes student information to the Service layer.
3. The Service layer handles the application logic.
4. The DAO layer performs database operations using JDBC.
5. The results are returned to the GUI and displayed to the user.

## How to Run

1. Clone the repository.
2. Import the project into Eclipse IDE.
3. Create the MySQL database.
4. Create the student table according to the Student model and DAO implementation.
5. Configure the database connection details.
6. Add the MySQL JDBC driver.
7. Run `StudentManagementGUi.java`.

---

**Project:** Student Management System

**Status:** In Progress

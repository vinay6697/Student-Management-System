Student Management System – Java Swing

A simple Student Management System built using Java Swing to manage student records through a graphical user interface.

The application allows users to add, search, update and delete student details. It uses a separate Service layer to handle application operations instead of putting all the logic inside the GUI.

Features

- Add new student records.
- Search for a student using Student ID.
- Update existing student details.
- Delete student records.
- Clear input fields.
- Display messages for successful operations and invalid inputs.

Student Details

Each student record contains:

- Student ID
- Name
- Age
- Course
- Percentage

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

Technologies Used

- Java
- Java Swing
- JDBC
- MySQL (if configured)

Application Screenshot

_Add a screenshot of the application here._

What I Practised

- Creating desktop applications using Java Swing.
- Working with JFrame, JPanel, JLabel, JTextField and JButton.
- Handling button events using ActionListener.
- Connecting GUI components with Service layer methods.
- Organizing code into separate packages and layers.
- Handling exceptions and user inputs.

How to Run

1. Clone the repository.
2. Import the project into Eclipse.
3. Configure the database connection.
4. Add the required JDBC driver.
5. Run StudentManagementGUI.java.

---

Project Status: Completed

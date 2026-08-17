# Employee Management System

The Employee Management System is a Java-based console application designed to manage employee records efficiently. The application allows users to add, view, search, update, and delete employee details through a simple menu-driven interface.

This project is developed using Core Java and Object-Oriented Programming concepts. It uses ArrayList to store employee records and Scanner to accept input from the user.

## Features

- Add Employee
- View All Employees
- Search Employee by ID
- Update Employee Details
- Delete Employee
- Store Employee Name, Department, and Salary
- Simple Menu-Driven Console Interface

## Technologies Used

- Java
- Core Java
- Object-Oriented Programming (OOP)
- ArrayList
- Scanner

## File Name

EmployeeManagementSystem.java

## Application Menu

=================================
    EMPLOYEE MANAGEMENT SYSTEM
=================================
1. Add Employee
2. View Employees
3. Search Employee
4. Update Employee
5. Delete Employee
6. Exit
=================================

## How It Works

The application starts by displaying a menu with different employee management options.

The user can select an option by entering the corresponding number.

### Add Employee

The user can add a new employee by entering:

- Employee ID
- Employee Name
- Department
- Salary

Example:

Enter Employee ID: 101
Enter Employee Name: Rahul
Enter Department: IT
Enter Salary: 45000

Employee added successfully!

### View Employees

Displays all employee records stored in the system.

Example:

------ Employee List ------

ID: 101 | Name: Rahul | Department: IT | Salary: ₹45000.0
ID: 102 | Name: Priya | Department: HR | Salary: ₹40000.0

### Search Employee

Users can search for an employee using the Employee ID.

Example:

Enter Employee ID: 101

ID: 101 | Name: Rahul | Department: IT | Salary: ₹45000.0

If the employee does not exist:

Employee not found.

### Update Employee

Users can update the name, department, and salary of an existing employee.

Example:

Enter Employee ID to update: 101
Enter New Name: Rahul Kumar
Enter New Department: Development
Enter New Salary: 50000

Employee updated successfully!

### Delete Employee

Users can delete an employee record using the Employee ID.

Example:

Enter Employee ID to delete: 101

Employee deleted successfully!

### Exit

Selecting option 6 closes the application.

Thank you for using Employee Management System!

## Java Concepts Used

This project demonstrates the following Java concepts:

- Classes and Objects
- Constructors
- Methods
- Object-Oriented Programming
- ArrayList
- Scanner
- For Loop
- While Loop
- If-Else Statements
- Switch Case
- Static Methods
- Variables and Data Types
- User Input Handling

## How to Run

### Step 1: Save the File

Save the Java program as:

EmployeeManagementSystem.java

### Step 2: Compile

Open the terminal in the project folder and run:

javac EmployeeManagementSystem.java

### Step 3: Run

java EmployeeManagementSystem

## Sample Output

=================================
    EMPLOYEE MANAGEMENT SYSTEM
=================================
1. Add Employee
2. View Employees
3. Search Employee
4. Update Employee
5. Delete Employee
6. Exit
=================================

Enter your choice: 1

Enter Employee ID: 101
Enter Employee Name: Rahul
Enter Department: IT
Enter Salary: 45000

Employee added successfully!

## Project Structure

employee-management-system-java/
|
├── EmployeeManagementSystem.java
└── README.md

## Future Enhancements

The project can be improved by adding:

- MySQL database integration using JDBC
- Employee login and authentication
- Employee attendance management
- Employee performance tracking
- Salary and payroll management
- Employee email and contact details
- GUI using Java Swing or JavaFX
- Admin dashboard
- Department-wise employee reports

## Author

Radhika

## License

This project is created for educational and learning purposes.

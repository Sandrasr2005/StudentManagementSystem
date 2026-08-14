# Student Management System

## Overview

The **Student Management System** is a Python-based console application that uses **SQLite** to manage students, courses, enrollments, grades, and system users.

The application provides separate access levels for **admin** and **staff** users. Administrators have additional permissions, such as deleting students and courses and managing system users.

## Features

### User Management

* User registration
* User login and authentication
* Admin and staff roles
* Admin-only user management
* Add users with `admin` or `staff` roles
* View registered users

### Student Management

* Add students
* View students
* Update student information
* Delete students (admin only)
* Store:

  * Name
  * Email
  * Phone
  * Date of birth
  * Address

### Course Management

* Add courses
* View courses
* Update courses
* Delete courses (admin only)
* Store course name and credits

### Enrollment Management

* Enroll students in courses
* View enrollment records
* Assign grades
* Supported grades:

  * A
  * B
  * C
  * D
  * F

### Reports

* Total number of students
* Total number of courses
* Total number of enrollments

## Technologies Used

* **Python 3**
* **SQLite**
* **sqlite3** Python standard library

No external Python packages are required.

## Project Structure

```text
Student Management System/
│
├── main.py
├── Student_management.db
└── README.md
```

> `Student_management.db` is created automatically when the application is run. It does not need to be created manually.

## Requirements

Make sure Python 3 is installed on your computer.

Check the Python version with:

```bash
python --version
```

or:

```bash
python3 --version
```

## Installation

### 1. Clone or download the project

Download the project files to your computer.

### 2. Open the project directory

```bash
cd "Student Management System"
```

### 3. Run the application

```bash
python main.py
```

On systems where Python 3 is invoked using `python3`:

```bash
python3 main.py
```

## Database

The application uses SQLite and automatically creates the following tables:

### `users`

Stores login and role information.

| Column     | Description        |
| ---------- | ------------------ |
| `id`       | Unique user ID     |
| `username` | Unique username    |
| `password` | User password      |
| `role`     | `admin` or `staff` |

### `students`

Stores student information.

| Column    | Description          |
| --------- | -------------------- |
| `id`      | Unique student ID    |
| `name`    | Student name         |
| `email`   | Unique email address |
| `phone`   | Phone number         |
| `dob`     | Date of birth        |
| `address` | Student address      |

### `courses`

Stores course information.

| Column    | Description              |
| --------- | ------------------------ |
| `id`      | Unique course ID         |
| `name`    | Unique course name       |
| `credits` | Number of course credits |

### `enrollments`

Connects students with courses.

| Column       | Description                |
| ------------ | -------------------------- |
| `id`         | Unique enrollment ID       |
| `student_id` | ID of the enrolled student |
| `course_id`  | ID of the selected course  |
| `grade`      | Student grade              |

Foreign keys are enabled to maintain relationships between students, courses, and enrollments.

## Default Admin Account

The first time the application runs, it automatically creates an administrator account if one does not already exist.

```text
Username: admin
Password: admin123
Role: admin
```

For a real-world application, the default password should be changed and passwords should be stored using secure hashing rather than plain text.

## User Roles

### Admin

The administrator can:

* Manage students
* Add, view, update, and delete students
* Manage courses
* Add, view, update, and delete courses
* Manage enrollments
* Assign grades
* View reports
* Manage users

### Staff

Staff users can:

* Add students
* View students
* Update students
* Add courses
* View courses
* Update courses
* Manage enrollments
* Assign grades
* View reports

Staff users cannot delete students or courses or access user management.

## Application Flow

```text
Start Application
       |
       v
   Main Menu
       |
   +---+---+
   |       |
Register  Login
           |
           v
      Authentication
           |
           v
      Student Management
      Course Management
      Enrollment Management
      Reports
      User Management (Admin)
           |
           v
         Logout
```

## Error Handling

The application handles several common errors, including:

* Empty required student fields
* Duplicate usernames
* Duplicate student emails
* Duplicate course names
* Invalid numeric IDs
* Invalid credit values
* Invalid grades
* Invalid student/course IDs
* Attempts to delete records that have related enrollment records

## Security Note

This project is intended primarily for learning and demonstration purposes.

Currently, passwords are stored directly in the SQLite database. For production use, the authentication system should be improved by:

* Hashing passwords using a secure password-hashing algorithm
* Adding password-change functionality
* Adding stronger input validation
* Using secure session handling
* Restricting administrative operations appropriately

## Future Improvements

Possible future enhancements include:

* Student search and filtering
* Student profile display
* GPA calculation
* Attendance management
* Semester management
* Course search
* Enrollment deletion
* User deletion and password updates
* Export reports to CSV or PDF
* Improved command-line interface
* Graphical user interface using Tkinter
* Web-based interface
* Password hashing
* More detailed reporting and statistics


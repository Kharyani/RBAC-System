# Role-Based Access Control (RBAC) System

## Overview

The Role-Based Access Control (RBAC) System is a Python-based command-line application that manages user authentication and authorization using predefined roles and permissions. The system allows users to register, log in securely, and perform actions based on their assigned roles. It demonstrates the implementation of authentication, authorization, secure password storage, activity logging, and persistent data management using JSON files.

---

## Features

* User Registration
* User Login Authentication
* Secure Password Hashing (SHA-256)
* Role-Based Access Control (RBAC)
* Admin, Manager, and User Roles
* Permission Validation for Every Action
* Access Denied Protection for Unauthorized Operations
* Activity Logging System
* Persistent User Storage Using JSON
* Case-Insensitive Role Handling
* Modular Project Structure
* Clean Command-Line Interface (CLI)

---

## User Roles and Permissions

| Permission   | Admin | Manager | User |
| ------------ | ----- | ------- | ---- |
| View Data    | ✅     | ✅       | ✅    |
| Add Data     | ✅     | ✅       | ❌    |
| Edit Data    | ✅     | ✅       | ❌    |
| Delete Data  | ✅     | ❌       | ❌    |
| Assign Roles | ✅     | ❌       | ❌    |

---

## Project Structure

RBAC-System/

├── main.py

├── auth.py

├── permissions.py

├── database.py

├── logger.py

├── users.json

├── activity.log

├── README.md

└── requirements.txt

---

## Technologies Used

* Python 3.x
* JSON File Storage
* Hashlib (Password Hashing)
* File Handling
* Modular Programming

---

## Installation

1. Clone the repository:

git clone https://github.com/your-username/RBAC-System.git

2. Navigate to the project folder:

cd RBAC-System

3. Run the application:

python main.py

---

## Usage

### Register a User

1. Select Register from the main menu.
2. Enter a username.
3. Enter a password.
4. Assign a role (Admin, Manager, or User).

### Login

1. Select Login from the main menu.
2. Enter your username and password.
3. Access the dashboard according to your assigned role.

### Perform Actions

After logging in, users can perform actions allowed by their role. Unauthorized actions will display:

Access Denied!

---

## Activity Logging

All successful and denied actions are recorded in:

activity.log

This helps track user activities and system usage.

---

## Security Features

* Passwords are stored using SHA-256 hashing.
* User credentials are never stored in plain text.
* Role permissions are verified before every operation.
* Unauthorized actions are blocked automatically.

---

## Learning Outcomes

This project demonstrates:

* Authentication and Authorization
* Role-Based Access Control (RBAC)
* Password Hashing
* JSON Data Persistence
* Modular Python Programming
* File Handling and Logging
* Access Control Mechanisms

---

## Future Improvements

* SQLite Database Integration
* Graphical User Interface (Tkinter)
* Session Timeout / Auto Logout
* Password Reset Functionality
* User Profile Management
* Export User Reports to CSV/PDF

---

## Author

Kashish Haryani

Python Developer | Machine Learning Enthusiast

---

## License

This project is developed for educational and learning purposes.

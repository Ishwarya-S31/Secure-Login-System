🔐 Secure Login System

📌 Project Overview
The Secure Login System is a web-based authentication application developed using Python Flask, SQLite, HTML, and CSS. It provides secure user registration and login functionality with password hashing and session management.

The project aims to protect user accounts and provide authenticated access to a personalized dashboard.

🚀 Features
- User Registration
- Secure User Login
- Password Hashing using bcrypt
- SQLite Database Integration
- Input Validation
- Session Management
- Protected Dashboard
- Logout Functionality
- Duplicate Username Prevention
- Invalid Login Detection
- Clean Blue and White User Interface

🛠️ Technologies Used
- Python
- Flask
- SQLite
- bcrypt
- HTML5
- CSS3

📂 Project Structure

text
Secure-Login-System/
│
├── app.py
├── requirements.txt
├── users.db
│
├── templates/
│   ├── register.html
│   ├── login.html
│   └── dashboard.html
│
└── static/
    └── style.css

🔒 Security Features
- Passwords are hashed using bcrypt before storage.
- SQL queries use parameterized statements to help prevent SQL injection.
- Session management maintains authenticated user access.
- Dashboard access is restricted to logged-in users.
- Input validation helps prevent invalid registrations.

🧪 Testing
- Successful user registration
- Login with valid credentials
- Rejection of invalid login credentials
- Duplicate username validation
- Protected dashboard access
- Logout and session clearing

🎯 Project Objective
To develop a secure and user-friendly authentication system that demonstrates web development, database integration, and fundamental security practices.

📄 License
This project is developed for educational and internship purposes.

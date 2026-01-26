User Authentication System

A backend application built using Node.js and Express that provides secure user registration, login, and password management with encrypted password storage using bcrypt.

🚀 Features

User registration with encrypted passwords

Secure login authentication

Password change functionality

Password validation rules

SQLite database for persistent storage

RESTful API design

🛠️ Tech Stack

Node.js

Express.js

SQLite

bcrypt

JavaScript (ES6)

📂 Project Structure
.
├── app.js
├── userData.db
├── package.json
└── package-lock.json

🔐 Security Implementation

Passwords are hashed using bcrypt

Plain-text passwords are never stored

Password validation enforces minimum length

Secure password comparison using hashing

📌 API Endpoints
Register User

POST /register
Creates a new user account after validating username and password.

Validations:

Username must be unique

Password length must be greater than 4 characters

Login User

POST /login
Authenticates user credentials and verifies encrypted password.

Change Password

PUT /change-password
Allows users to update their password after validating the current password.

⚙️ Key Concepts Used

REST API architecture

Password hashing and comparison

Input validation

SQL queries with SQLite

Async/Await

Express middleware usage

▶️ How to Run Locally
git clone <repository-url>
cd user-authentication-system
npm install
node app.js


Server runs at:

http://localhost:3000/

📌 Future Enhancements

JWT-based authentication

Role-based authorization

Input sanitization to prevent SQL injection

Environment-based configuration

API rate limiting

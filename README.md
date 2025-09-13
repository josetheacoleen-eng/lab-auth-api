# Lab Authentication API

## Description
This project demonstrates how to implement a secure authentication API using Express.js, MySQL, and JWT. It includes signup, login, logout, and protected profile routes. Postman was used for endpoint testing, with a focus on password hashing and token-based authentication.

## Author
Thea Coleen Jose

## Tech Stack
- Express.js
- MySQL
- JWT
- Bcrypt
- Postman

## Features
- User registration with encrypted password storage
- User login returning a signed JWT
- Logout functionality
- Protected profile endpoint secured by JWT verification

## Installation
1. Install required packages:
npm init -y
npm install express mysql2 jsonwebtoken bcrypt dotenv
2. Create a MySQL database with a users table.
3. Add DB credentials and JWT secret inside a .env file.

## Usage
- POST /auth/signup → Create a new account
- POST /auth/login → Authenticate and get JWT
- POST /auth/logout → End session (token removed client-side)
- GET /profile → Access protected user profile with valid token
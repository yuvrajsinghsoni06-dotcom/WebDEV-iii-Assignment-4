# Lab 4 - Secure Connect and Communication Platform

Backend project (Web Dev III, Unit 4) built with Node.js, Express, JWT, bcrypt, dotenv and Socket.IO.
Data is stored in memory (arrays), so it resets when the server restarts.

## Features
- Signup and login with bcrypt password hashing
- JWT authentication and protected routes
- Role-based access control (user / admin)
- Secure Notes API (CRUD, each user sees only their own notes)
- Real-time chat using Socket.IO (JWT-secured)
- Event-driven logging using EventEmitter



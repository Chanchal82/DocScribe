DocScribe

A full-stack healthcare management web application that streamlines doctor-patient interactions, appointment scheduling, and doctor verification through a secure, role-based platform.

Features
Secure Authentication — JWT-based authentication and authorization to protect user data and restrict access based on role (patient/doctor/admin).
Real-Time Appointment Notifications — Doctors receive real-time updates when new appointments are booked, without needing to refresh.
Admin Panel — Dedicated admin interface for managing user registrations and verifying doctor credentials before they go live on the platform.
REST API Backend — Clean, modular REST API built with Express.js, handling authentication, appointments, and user management.
Tech Stack
Frontend: React.js
Backend: Node.js, Express.js
Database: MongoDB
Authentication: JWT (JSON Web Tokens)
How It Works
Patients register/log in and book appointments with available doctors.
Doctors receive real-time notifications for new appointment bookings.
New doctor accounts go through an admin verification step before becoming active on the platform.
All data access is protected via JWT-authenticated API routes.
Getting Started
bash
# Clone the repository
git clone https://github.com/Chanchal82/DocScribe.git
cd DocScribe

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install

# Set up environment variables (.env)
# MONGO_URI=your_mongodb_connection_string
# JWT_SECRET=your_jwt_secret

# Run backend
cd ../backend
npm start

# Run frontend
cd ../frontend
npm start
Author

Chanchal Choudhary GitHub · LinkedIn

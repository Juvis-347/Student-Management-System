# EduTrack — Student Management System

A full-stack Student Management System built with React, Node.js, PostgreSQL, and JWT authentication.

## Tech Stack

**Backend:** Node.js + Express, PostgreSQL, JWT Auth, PDFKit  
**Frontend:** React 18 + TypeScript, Vite, Tailwind CSS, Recharts  

## Features

- 🔐 JWT authentication with role-based access (Admin / Teacher / Student)
- 👥 Student profiles, enrollment, guardian info
- 🏫 Class and subject management
- ✅ Daily attendance marking with status (Present / Absent / Late / Excused)
- 📊 Grade entry per exam, weighted averages, letter grades
- 📄 PDF report card generation (download per student)
- 📈 Dashboard with charts, grade distribution, activity feed
- 📢 Announcements by role

## Project Structure

```
student-management-system/
├── backend/
│   ├── src/
│   │   ├── config/        # DB connection, SQL schema
│   │   ├── controllers/   # Auth, Students, Attendance, Grades, Reports
│   │   ├── middleware/    # JWT auth + role guard
│   │   ├── routes/        # Express router
│   │   └── utils/         # Seed script
│   ├── .env.example
│   └── package.json
└── frontend/
    ├── src/
    │   ├── components/    # Layout, modals
    │   ├── context/       # Auth context
    │   ├── pages/         # All page components
    │   └── utils/         # Axios client
    └── package.json
```

## Setup

### 1. PostgreSQL

Create a database:
```sql
CREATE DATABASE student_management;
```

### 2. Backend

```bash
cd backend
cp .env.example .env
# Edit .env — set DATABASE_URL and JWT_SECRET

npm install
npm run seed      # Creates schema + seeds demo data
npm run dev       # Starts on http://localhost:5000
```

### 3. Frontend

```bash
cd frontend
npm install
npm run dev       # Starts on http://localhost:5173
```

## Demo Credentials

| Role    | Email                                    | Password      |
|---------|------------------------------------------|---------------|
| Admin   | admin@school.edu                         | Admin@123     |
| Teacher | sarah.johnson@school.edu                 | Teacher@123   |
| Student | alex.thompson@student.school.edu         | Student@123   |

## API Endpoints

| Method | Path                              | Auth        | Description              |
|--------|-----------------------------------|-------------|--------------------------|
| POST   | /api/auth/login                   | Public      | Login                    |
| GET    | /api/auth/me                      | Any         | Current user             |
| GET    | /api/students                     | Admin/Teacher | List students          |
| POST   | /api/students                     | Admin       | Create student           |
| GET    | /api/classes                      | Any         | List classes             |
| GET    | /api/class-subjects               | Any         | Class-subject mappings   |
| POST   | /api/attendance                   | Admin/Teacher | Mark attendance        |
| GET    | /api/attendance/summary           | Any         | Attendance summary       |
| GET    | /api/exams                        | Any         | List exams               |
| POST   | /api/exams                        | Admin/Teacher | Create exam            |
| POST   | /api/grades                       | Admin/Teacher | Submit grades          |
| GET    | /api/grades/student/:id/summary   | Any         | Student grade summary    |
| GET    | /api/reports/student/:id          | Any         | Download PDF report      |
| GET    | /api/dashboard/stats              | Any         | Dashboard statistics     |
"# Student-Management-System" 

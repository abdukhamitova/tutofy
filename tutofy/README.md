# Tutofy — EdTech Platform

A full-stack online tutoring platform built with a microservices architecture. Students can find tutors, enroll in courses, complete quizzes and assignments, and earn certificates. Tutors can manage courses, lessons, grades, and schedules. Admins have full control over users and payments.

## Tech Stack

**Frontend**
- React 18 + Vite
- React Router v6
- Axios
- JWT authentication

**Backend**
- 16 Go microservices
- REST API Gateway
- gRPC for inter-service communication
- PostgreSQL (per-service databases)
- Docker + Docker Compose

## Microservices

| Service | Responsibility |
|---|---|
| auth-service | Registration, login, JWT, Google OAuth |
| user-service | User profiles |
| course-service | Course CRUD, publishing |
| lesson-service | Lessons within courses |
| quiz-service | Quizzes and questions |
| assignment-service | Assignments per lesson |
| submission-service | Student assignment submissions |
| grading-service | Grades and feedback |
| enrollment-service | Course enrollments |
| progress-service | Lesson completion tracking |
| certificate-service | Certificate generation |
| payment-service | Payment processing |
| review-service | Course reviews and ratings |
| messaging-service | Student–tutor messaging |
| notification-service | Notifications |
| media-service | File uploads |

## Features

**Student**
- Browse and enroll in courses
- Watch lessons, take quizzes, submit assignments
- Track progress and view grades
- Download certificates
- Message tutors
- Make payments

**Tutor**
- Create and publish courses with lessons
- Build quizzes and assignments
- Grade student submissions
- View student analytics
- Manage schedule

**Admin**
- Manage all users and courses
- View payment history
- Platform-wide oversight

## Getting Started

```bash
git clone https://github.com/abdukhamitova/tutofy.git
cd tutofy
docker-compose up --build
```

Frontend: http://localhost:5173  
API Gateway: http://localhost:8080

## Project Structure

```
tutofy/
├── frontend/          # React application
├── api-gateway/       # REST API gateway
├── services/          # Go microservices
│   ├── auth-service/
│   ├── course-service/
│   ├── quiz-service/
│   └── ...
└── docker-compose.yml
```

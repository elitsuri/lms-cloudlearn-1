# LMS CloudLearn

> A learning management system with courses, quizzes, and certificates

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Django, Angular, Stripe, PostgreSQL

## 🏗️ Architecture
Backend service with Django, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/lms-cloudlearn
cd lms-cloudlearn

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```

# Project Management API

Simple REST API for managing user projects.  
Built with Laravel and PostgreSQL.

This project demonstrates authentication, authorization, and RESTful API design.

---

## Tech Stack

- Laravel
- PostgreSQL
- Laravel Sanctum
- PHP

---

## Features

- User registration
- User login
- Token-based authentication
- Protected routes
- Project CRUD (Create, Read, Update, Delete)
- Users can only access their own projects
- Input validation

---

## Installation

1. Clone repository

git clone https://github.com/your-username/project-management-api.git  
cd project-management-api

2. Install dependencies

composer install

3. Setup environment

cp .env.example .env  
php artisan key:generate  

4. Configure PostgreSQL in `.env`

DB_CONNECTION=pgsql  
DB_HOST=127.0.0.1  
DB_PORT=5432  
DB_DATABASE=your_database  
DB_USERNAME=your_username  
DB_PASSWORD=your_password  

5. Run migrations

php artisan migrate

6. Start server

php artisan serve

---

## API Endpoints

### Authentication

POST /api/auth/register  
POST /api/auth/login  

### Projects (Requires Bearer Token)

GET /api/projects  
POST /api/projects  
GET /api/projects/{id}  
PUT /api/projects/{id}  
DELETE /api/projects/{id}  

---

## Authentication Header Example

Authorization: Bearer YOUR_TOKEN

---

## Example Response

{
  "id": 1,
  "name": "Sample Project",
  "description": "Backend portfolio project",
  "created_at": "2026-02-27T10:00:00.000000Z"
}

---

## Notes

Backend-only project created as portfolio practice.
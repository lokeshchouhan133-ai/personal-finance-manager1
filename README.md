# Personal Finance Manager

A full-featured REST API for personal finance management built with **Java 17 + Spring Boot 3.x**.

## Features
- User registration & session-based authentication
- Full CRUD for financial transactions (income & expenses)
- Default + custom category management
- Savings goals with automatic progress tracking
- Monthly & yearly financial reports

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 17 |
| Framework | Spring Boot 3.2 |
| Security | Spring Security (session-based) |
| Database | H2 (in-memory) |
| Build | Maven |
| Testing | JUnit 5, Mockito |

---

## Local Setup

### Prerequisites
- Java 17+
- Maven 3.8+

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/personal-finance-manager.git
cd personal-finance-manager

# 2. Build the project
mvn clean install

# 3. Run the application
mvn spring-boot:run
```

The API will be available at: `http://localhost:8080/api`

### Run Tests

```bash
mvn test
```

### Run with Coverage Report

```bash
mvn clean verify
# Report at: target/site/jacoco/index.html
```

---

## API Documentation

### Base URL
```
http://localhost:8080/api
```

All endpoints except `/api/auth/register` and `/api/auth/login` require authentication via session cookie.

---

### 1. Authentication

#### Register
```
POST /api/auth/register
Content-Type: application/json

{
  "username": "user@example.com",
  "password": "password123",
  "fullName": "John Doe",
  "phoneNumber": "+1234567890"
}
```
Response `201`:
```json
{ "message": "User registered successfully", "userId": 1 }
```

#### Login
```
POST /api/auth/login
Content-Type: application/json

{
  "username": "user@example.com",
  "password": "password123"
}
```
Response `200` (sets session cookie):
```json
{ "message": "Login successful" }
```

#### Logout
```
POST /api/auth/logout
```
Response `200`:
```json
{ "message": "Logout successful" }
```

---

### 2. Transactions

#### Create Transaction
```
POST /api/transactions
{
  "amount": 50000.00,
  "date": "2024-01-15",
  "category": "Salary",
  "description": "January Salary"
}
```

#### Get Transactions (with optional filters)
```
GET /api/transactions?startDate=2024-01-01&endDate=2024-01-31&categoryId=1
```

#### Update Transaction
```
PUT /api/transactions/{id}
{
  "amount": 60000.00,
  "description": "Updated description"
}
```
> Note: The `date` field cannot be modified after creation.

#### Delete Transaction
```
DELETE /api/transactions/{id}
```

---

### 3. Categories

#### Get All Categories
```
GET /api/categories
```
Returns all default categories + user's custom categories.

#### Create Custom Category
```
POST /api/categories
{
  "name": "SideBusinessIncome",
  "type": "INCOME"
}
```

#### Delete Custom Category
```
DELETE /api/categories/{name}
```
> Default categories cannot be deleted. Categories with associated transactions cannot be deleted.

**Default categories:**
- INCOME: `Salary`
- EXPENSE: `Food`, `Rent`, `Transportation`, `Entertainment`, `Healthcare`, `Utilities`

---

### 4. Savings Goals

#### Create Goal
```
POST /api/goals
{
  "goalName": "Emergency Fund",
  "targetAmount": 5000.00,
  "targetDate": "2026-01-01",
  "startDate": "2025-01-01"
}
```
> `startDate` defaults to today if omitted.

#### Get All Goals
```
GET /api/goals
```

#### Get Single Goal
```
GET /api/goals/{id}
```

#### Update Goal
```
PUT /api/goals/{id}
{
  "targetAmount": 6000.00,
  "targetDate": "2026-06-01"
}
```

#### Delete Goal
```
DELETE /api/goals/{id}
```

---

### 5. Reports

#### Monthly Report
```
GET /api/reports/monthly/{year}/{month}
```
Example: `GET /api/reports/monthly/2024/1`

#### Yearly Report
```
GET /api/reports/yearly/{year}
```
Example: `GET /api/reports/yearly/2024`

---

## Error Codes

| Code | Meaning |
|---|---|
| 400 | Bad Request — validation error or invalid input |
| 401 | Unauthorized — not logged in or bad credentials |
| 403 | Forbidden — accessing another user's resource |
| 404 | Not Found — resource doesn't exist |
| 409 | Conflict — duplicate data (e.g. email already registered) |

---

## Deployment on Render

### Step 1 — Push to GitHub
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/personal-finance-manager.git
git push -u origin main
```

### Step 2 — Deploy on Render
1. Go to [https://render.com](https://render.com) and sign up/log in.
2. Click **New → Web Service**.
3. Connect your GitHub repository.
4. Configure:
   - **Environment**: Docker
   - **Branch**: main
   - **Plan**: Free
5. Click **Create Web Service**.
6. Wait ~3-5 minutes for the first build to complete.
7. Your API will be live at: `https://YOUR-SERVICE-NAME.onrender.com/api`

### Step 3 — Run the Test Script
```bash
bash financial_manager_tests.sh https://YOUR-SERVICE-NAME.onrender.com/api
```

> **Note:** Free-tier Render services spin down after inactivity. The first request after sleep may take 30-60 seconds. The test script accounts for this.

---

## Design Decisions

- **Session-based auth** over JWT: simpler for this use case, natively supported by Spring Security.
- **H2 in-memory DB**: lightweight, zero-config, ideal for this scope.
- **Layered architecture**: Controller → Service → Repository with DTOs separating concerns.
- **Global exception handler** (`@ControllerAdvice`): consistent error responses across all endpoints.
- **Category uniqueness**: custom categories are unique per user; names cannot clash with default categories.
- **Progress calculation**: savings goal progress = (total income − total expenses) since goal start date, capped at 0 on the lower bound.

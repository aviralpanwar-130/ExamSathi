# Architecture

Capture high-level design (HLD), major flows, components, and system boundaries.

# 🏗️ ExamSathi - Architecture Overview

---

# 🧠 1. Backend Architecture

## 📌 Tech Stack
- Node.js
- Express.js
- TypeScript
- Prisma ORM

---

## 📌 Architecture Pattern

We are using:

> **Modular Monolith + Layered Architecture (Service Layer)**

### 🔹 Key Principles:
- Single deployable backend (monolith)
- Code divided into independent modules
- Clear separation of concerns

---

## 📁 Backend Sample Folder Structure
backend/
├── src/
│ ├── modules/
│ │ ├── exam/
│ │ │ ├── exam.controller.ts
│ │ │ ├── exam.service.ts
│ │ │ ├── exam.repository.ts
│ │ │ ├── exam.types.ts
│ │ │
│ │ ├── user/
│ │ ├── search/
│ │ ├── ai/ (future)
│ │
│ ├── common/
│ │ ├── db/
│ │ ├── utils/
│ │ ├── middleware/
│ │
│ ├── config/
│ ├── app.ts
│ └── server.ts


---

## 🔁 Request Flow
Route → Controller → Service → Repository → Database


### Responsibilities:

- **Controller**
  - Handles request/response
  - Calls service layer

- **Service**
  - Business logic
  - Data transformation

- **Repository**
  - Database interaction (via Prisma) or For Complex queries raw sql

---

## 🧩 Example Flow
GET /exams

Controller → examService.getAllExams()
Service → examRepository.findAll()
Repository → Prisma query


---

## 🚀 Scalability Strategy

Future extraction into microservices:

- `ai-service`
- `search-service`
- `user-service`

---

## ⚠️ Design Guidelines

- Keep modules independent
- Avoid cross-module tight coupling
- Use interfaces/types for contracts
- Use environment variables for configs

---

# 🗄️ 2. Database Architecture

## 📌 Tech Stack
- PostgreSQL
- Prisma ORM

---

## 📌 Approach

- Relational database (structured data)
- Schema-first design using Prisma
- Migrations handled via Prisma

---

## 📊 Data Categories

### 1. Core Data (High Volume)
- Exams
- Dates
- Eligibility
- Job details

---

### 2. User Data (Future)
- Users
- Preferences
- Saved exams

---

## 📌 Data Strategy

### 🔥 Hot Data
- Recent exams (active/ongoing)
- Frequently accessed data

### ❄️ Cold Data
- Old exams (archived or summarized)

---

## 📌 Query Strategy

- Use Prisma ORM for most queries
- Use raw SQL for:
  - complex joins
  - aggregations
  - performance-critical queries

---

## 📌 Indexing (Future)

- Index on:
  - exam name
  - category
  - last date

---

## 📌 Scalability Plan

- Add caching (Redis)
- Introduce read replicas (future)
- Move to search engine (Elasticsearch) if needed

---

# 🐳 3. Docker & Infrastructure

## 📌 Approach

- Containerized services using Docker
- Local orchestration via docker-compose

---

## 📁 Structure
infra/
├── docker-compose.yml


---

## 📌 Benefits

- Consistent environment across machines
- Easy deployment
- Service isolation
- Scalable infrastructure

---

## 🚀 Future Enhancements

- Add Redis container
- Add Nginx (reverse proxy)
- CI/CD pipeline integration
- Cloud deployment (AWS/GCP)

---

# 🎨 4. Frontend Architecture

(To be defined later)

---

# ⚡ Final Notes

- Start simple, scale gradually
- Focus on clean structure over complexity
- Design for extensibility from day 1
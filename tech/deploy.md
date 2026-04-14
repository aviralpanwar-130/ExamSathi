# 🚀 ExamSathi - Deployment Strategy

---

# 🧠 Overview

We are using a **Monorepo (Single Git Repository)** strategy to manage and deploy all parts of the application.

This allows:
- Simpler development workflow
- Easier management of codebase
- Faster iteration during early stages

---

# 📦 Repository Structure
ExamSathi/
├── frontend/ # Next.js app
├── backend/ # Node.js + Express API
├── infra/ # Docker & deployment configs
├── tech/ # Documentation
├── product/ # PRD & product docs



---

# 🌐 Deployment Platforms

## 🎨 Frontend

- Platform: Vercel
- Framework: Next.js

### Key Points:
- Connected directly to GitHub repo
- Root directory: `/frontend`
- Automatic deployments on push
- Optimized for SEO and performance

---

## ⚙️ Backend

- Platform: Render
- Runtime: Node.js (Dockerized)

### Key Points:
- Connected to same GitHub repo
- Root directory: `/backend`
- Uses Docker for consistent environment
- Environment variables managed via dashboard

---

## 🗄️ Database

- Primary Choice: Neon (Serverless PostgreSQL)
- Fallback Option: Supabase

### Key Points:
- Fully managed PostgreSQL database
- Free tier suitable for initial development
- Connection via DATABASE_URL (used by Prisma)

---

# 🔗 Deployment Flow

1. Code pushed to GitHub (single repo)
2. Vercel detects changes in `/frontend` → deploys frontend
3. Render detects changes in `/backend` → deploys backend
4. Backend connects to hosted PostgreSQL (Neon/Supabase)

---

# 🔐 Environment Variables

Each service manages its own environment variables:

## Backend:
- DATABASE_URL
- PORT
- API_KEYS (future)

## Frontend:
- NEXT_PUBLIC_API_URL

---

# 🐳 Docker Usage

- Backend is containerized using Docker
- Ensures consistency between local and production environments
- docker-compose used for local development

---

# ⚡ Benefits of This Setup

- Single source of truth (monorepo)
- Independent deployments for frontend & backend
- Free-tier friendly
- Scalable architecture
- Easy to migrate to advanced infra later

---

# 🚀 Future Enhancements

- Add Redis (caching)
- Add Nginx (reverse proxy)
- Setup CI/CD pipelines
- Move to cloud providers (AWS/GCP)
- Split into microservices if needed

---

# 🧠 Final Notes

- Keep deployments simple initially
- Focus on product development over infra complexity
- Scale infrastructure as user base grows
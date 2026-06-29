# FreelanceFlow

A full-stack freelancer marketplace demo built for intelligent talent discovery, project matching, and career growth.

---

## Why This Fits Xeno

FreelanceFlow is built around smarter engagement between clients and freelancers. It blends user profiles, project matching, skill signals, and outcome tracking into a marketplace experience that feels more like a growth platform than a simple listing app.

---

## Demo

### Live Application

- Local app: `http://localhost:5173`

### Walkthrough Video

- [Add walkthrough video link]

### Repository

- [This GitHub repository](https://github.com/Ginjalayamini/FreelanceFlow--Freelancer-Marketplace-Platform)

---

## Core Workflow

- Client creates projects with skills, budgets, and deadlines.
- Freelancers discover opportunities through skill-based matching and curated recommendations.
- Applications, reviews, and internships are tracked through the backend API.
- Learning paths help beginners build the right skills for freelance work.

---

## Architecture

- Frontend: React + Vite + Tailwind CSS
- Backend: Node.js + Express
- Database: Mongo-ready models, demo JSON store for local development
- Auth: JWT-based user sessions and role-aware routing
- Deployment: local development with frontend and backend running concurrently

---

## Features

- Project marketplace with search and skill matching
- Freelancer and client dashboards
- Reviews and ratings for completed work
- Internship discovery and application flow
- Beginner learning path support
- Demo credentials for immediate access
- Local seed data for quick development

---

## Run Locally

1. Install Node.js 18+ and npm.
2. From the project root run:
   - `npm install`
   - `npm run install:all`
   - `npm run seed`
   - `npm run dev`
3. Open `http://localhost:5173`

---

## API Overview

CRM API base URL: `http://localhost:5000/api`

- `GET /health`
- `GET /users`
- `GET /projects`
- `GET /projects/:id`
- `POST /auth/login`
- `POST /auth/register`
- `POST /applications`
- `GET /internships`
- `POST /seed`

---

## Notes

- Main app URL: `http://localhost:5173`
- API URL: `http://localhost:5000/api`
- Frontend can use `/api` through Vite proxy during local development.
- Backend seed script populates demo data for users, projects, and internships.

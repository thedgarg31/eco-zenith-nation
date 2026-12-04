<div align="center">

# 🌱 EcoZenith — Carbon Footprint & Sustainability Platform

**Track your emissions, take on green challenges and compete with your community**

![React](https://img.shields.io/badge/React-18-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?logo=tailwindcss&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white)

</div>

## Features

- 🧮 **Carbon calculator** — estimate emissions from daily activities using emission factors
- ⚡ **Energy dashboard, appliance tracker & simulator** — see where energy goes and what-if savings
- 🏆 **Challenges, goals, badges & leaderboard** — gamified sustainable actions
- 💬 **Community forum & eco news**
- 🏢 **Organisations & admin dashboard** — team-level tracking and reports
- 🔐 **JWT authentication** with hashed passwords and request validation

## Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query |
| Backend | Node.js, Express, express-validator, JWT, bcrypt, Nodemailer |
| Database | Prisma ORM on SQLite (17 models: users, actions, challenges, offsets, energy usage, badges, posts …) |

## Project structure

```text
src/
  pages/          # Dashboard, CarbonCalculator, EnergyDashboard, ChallengesGoals, Leaderboard, CommunityForum, AdminDashboard …
  components/     # UI building blocks (shadcn/ui)
backend/
  prisma/         # schema.prisma + seed.js
  src/
    controllers/  # auth, user, action, challenge, organization
    routes/       # REST routes incl. admin
    middleware/   # request validation
```

## Getting started

```bash
# Backend (http://localhost:5000)
cd backend
npm install
npx prisma migrate dev
npm run seed
npm run dev

# Frontend
cd ..
npm install
npm run dev
```

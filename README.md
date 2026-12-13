# Task Management System

A RESTful **Task Management API** built with **Node.js, Express, and MongoDB (Mongoose)** for Milestone 3.

**Live API:** https://task-management-system-vvi1.onrender.com

## Overview

Create, read, update, and delete tasks with status/priority filtering, keyword search, sorting, and summary statistics. The API validates input, returns consistent JSON responses, and uses centralized error handling.

## Tech Stack

- Node.js + Express
- MongoDB + Mongoose
- dotenv, CORS
- Deployed on Render + MongoDB Atlas

## Quick Links

- **Full documentation (setup, endpoints, examples):** [`task-management-system/README.md`](task-management-system/README.md)
- **Deployment guide:** [`task-management-system/DEPLOYMENT.md`](task-management-system/DEPLOYMENT.md)
- **Postman collection:** [`task-management-system/postman/`](task-management-system/postman/)
- **Screenshots:** [`task-management-system/screenshots/`](task-management-system/screenshots/)

## Quick Start (local)

```bash
cd task-management-system
npm install
cp .env.example .env   # then set MONGO_URI
npm run dev
```

The API runs on `http://localhost:5000` by default.

## Health Check

```bash
curl https://task-management-system-vvi1.onrender.com/
```

## Author

- **Aradhana M** — Full-Stack Web Development, Milestone 3

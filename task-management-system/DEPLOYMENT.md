# Deployment Guide (Render + MongoDB Atlas)

This guide deploys the Task Management API to **Render** (free tier) using **MongoDB Atlas** (free M0 cluster) for the database.

The repository is expected to be **public** and to contain the project files at the **repository root** (so `package.json`, `server.js`, and `render.yaml` sit at the top level). If the code lives in a subfolder, set Render's **Root Directory** to that folder.

Repository: `https://github.com/aradhanacornelius/Task-management-system-`

---

## Step 1 — Push the code to GitHub

1. Extract the project so that the files (`package.json`, `server.js`, `config/`, `controllers/`, `models/`, `routes/`, `middleware/`, `render.yaml`, etc.) are at the **root** of the repository.
2. Commit and push:

```bash
git add .
git commit -m "feat: complete task management REST API"
git push origin main
```

Do **not** commit `.env` or `node_modules` — `.gitignore` already excludes them.

---

## Step 2 — Create the MongoDB Atlas database

1. Sign in at <https://www.mongodb.com/cloud/atlas>.
2. Create a **free M0 cluster** (choose a region close to your Render region).
3. **Database Access → Add New Database User**
   - Authentication: password
   - Role: **Read and write to any database**
   - Save the username and password somewhere safe.
4. **Network Access → Add IP Address → Allow Access from Anywhere** (`0.0.0.0/0`).
   - Render uses dynamic IPs, so this is required.
5. **Clusters → Connect → Drivers** and copy the connection string:

```
mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
```

6. Add a database name before the `?`:

```
mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/taskManagementDB?retryWrites=true&w=majority
```

> If your password contains special characters (`@`, `:`, `/`, `#`, `?`, `%`), URL-encode them or choose a simpler password.

---

## Step 3 — Deploy on Render

### Option A — Blueprint (uses `render.yaml`)

1. In Render, click **New + → Blueprint**.
2. Connect the **public GitHub repository**.
3. Render detects `render.yaml`; click **Apply**.
4. When prompted, enter `MONGO_URI` (the Atlas connection string from Step 2).

### Option B — Manual Web Service

1. Click **New + → Web Service**.
2. Choose **Public Git repository** and paste:
   `https://github.com/aradhanacornelius/Task-management-system-`
3. Configure:
   - **Name:** task-management-system-api
   - **Branch:** `main`
   - **Runtime:** Node
   - **Root Directory:** leave blank if `package.json` is at the repo root; otherwise enter the subfolder
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Instance Type:** Free
4. Under **Environment Variables**, add:
   - `MONGO_URI` = your Atlas connection string
   - Do **not** set `PORT`; Render provides it automatically (the app uses `process.env.PORT`).
5. Click **Create Web Service** and wait for the deploy to finish.

---

## Step 4 — Verify the live API

Replace `<service>` with your Render subdomain, e.g. `task-management-system-api.onrender.com`.

```bash
# Health check
curl https://<service>.onrender.com/

# List tasks
curl https://<service>.onrender.com/api/tasks

# Create a task
curl -X POST https://<service>.onrender.com/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Live deploy test","priority":"High"}'

# Summary
curl https://<service>.onrender.com/api/tasks/stats
```

Expected: `200` for reads, `201` for create, and JSON responses. Import the Postman collection and point its `baseUrl` variable at the live URL to test everything.

---

## Step 5 — Add the live URL to the README

In `README.md`, replace the placeholder in the **Live API** section:

```md
- **Base URL:** https://<service>.onrender.com
```

Commit and push the change.

---

## Troubleshooting

| Symptom | Likely cause / fix |
| --- | --- |
| `MongoDB Connection Failed` | Atlas network access not opened (`0.0.0.0/0`), wrong username/password, or unencoded special characters in the password. |
| Build fails at `npm install` | Wrong Root Directory, or Node version too old. `engines.node` is set to `>=18`. |
| `API endpoint not found` for everything | Wrong Root Directory / Start Command, so the app isn't the one running. |
| Service sleeps / first request is slow | Render free services spin down after ~15 minutes idle; the first request takes ~30–60s to wake. Warm it up before a demo. |
| App exits right after start | Database connection failed and the server calls `process.exit(1)`; check the Render logs for the MongoDB error. |
| `PORT` conflicts | Don't set `PORT` manually on Render; let Render assign it. |

## Security notes

- Never commit `.env` or real credentials. Use Render's environment variables.
- These accounts may be created under a friend's email; that person should reset the passwords after setup and keep ownership.

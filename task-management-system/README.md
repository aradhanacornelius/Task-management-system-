# Task Management System — REST API

A backend REST API for managing tasks, built with **Node.js, Express.js, MongoDB and Mongoose**. Users can create, view, update and delete tasks, assign priorities and deadlines, and organise work by status. The API also supports filtering, searching, sorting and a task summary.

This project was built as Milestone 3 of the full-stack web development course.

## Live API

- **Base URL:** `https://task-management-system-vvi1.onrender.com`
- **Health check:** `GET https://task-management-system-vvi1.onrender.com/`

**Live endpoints**

| Method | Endpoint | Full URL |
| --- | --- | --- |
| `GET` | `/` | `https://task-management-system-vvi1.onrender.com/` |
| `POST` | `/api/tasks` | `https://task-management-system-vvi1.onrender.com/api/tasks` |
| `GET` | `/api/tasks` | `https://task-management-system-vvi1.onrender.com/api/tasks` |
| `GET` | `/api/tasks/:id` | `https://task-management-system-vvi1.onrender.com/api/tasks/:id` |
| `PATCH` | `/api/tasks/:id` | `https://task-management-system-vvi1.onrender.com/api/tasks/:id` |
| `DELETE` | `/api/tasks/:id` | `https://task-management-system-vvi1.onrender.com/api/tasks/:id` |
| `GET` | `/api/tasks/stats` | `https://task-management-system-vvi1.onrender.com/api/tasks/stats` |

> Free-tier note: the API may take ~30–60s to wake up after a period of inactivity.

## Features

**Core**
- Create a task
- View all tasks
- View a single task by ID
- Update a task (title, description, status, priority, due date)
- Delete a task
- Input validation (required title, allowed status/priority values)
- Centralised error handling with proper HTTP status codes
- MongoDB persistence via Mongoose

**Additional**
- Filter tasks by status
- Filter tasks by priority
- Search tasks by title
- Sort tasks by creation date or due date
- Task summary (total, pending, in progress, completed)

## Tech Stack

- **Node.js** — runtime
- **Express.js** — web framework and routing
- **MongoDB** — database
- **Mongoose** — ODM / schema modelling
- **dotenv** — environment variables
- **nodemon** — development auto-reload
- **Postman** — API testing

## Project Structure

```
task-management-system/
├── config/
│   └── db.js                 # MongoDB connection
├── controllers/
│   └── taskController.js     # Request handlers / business logic
├── middleware/
│   └── errorMiddleware.js    # Centralised error handling
├── models/
│   └── taskModel.js          # Mongoose schema and model
├── routes/
│   └── taskRoutes.js         # API route definitions
├── postman/
│   ├── TaskManagementSystem.postman_collection.json
│   └── TaskManagementSystem.postman_environment.json
├── .env.example
├── .gitignore
├── package.json
├── server.js                 # App entry point
└── README.md
```

## Getting Started

### Prerequisites

- Node.js (v18 or newer)
- npm
- A MongoDB database (local MongoDB or a free MongoDB Atlas cluster)

### Installation

```bash
# 1. Clone the repository
git clone <your-repository-url>
cd task-management-system

# 2. Install dependencies
npm install

# 3. Create your environment file
cp .env.example .env
```

Then edit `.env` and set your own values:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/taskManagementDB
```

### Run the server

```bash
# Development (auto-reload with nodemon)
npm run dev

# Production
npm start
```

When running locally, the API will be available at `http://localhost:5000`.

## Environment Variables

| Variable    | Description                    | Example                                              |
| ----------- | ------------------------------ | ---------------------------------------------------- |
| `PORT`      | Port the server listens on     | `5000`                                               |
| `MONGO_URI` | MongoDB connection string      | `mongodb://127.0.0.1:27017/taskManagementDB`         |

For MongoDB Atlas, use the `mongodb+srv://...` connection string provided by Atlas.

## API Endpoints

| Method   | Endpoint              | Description                                  |
| -------- | --------------------- | -------------------------------------------- |
| `GET`    | `/`                   | Check that the server is running             |
| `POST`   | `/api/tasks`          | Create a new task                            |
| `GET`    | `/api/tasks`          | Get all tasks (supports filters and sorting) |
| `GET`    | `/api/tasks/:id`      | Get a single task by ID                      |
| `PATCH`  | `/api/tasks/:id`      | Update a task                                |
| `DELETE` | `/api/tasks/:id`      | Delete a task                                |
| `GET`    | `/api/tasks/stats`    | Get task counts by status                    |

### Query parameters for `GET /api/tasks`

| Parameter  | Allowed values                              | Example                    |
| ---------- | ------------------------------------------- | -------------------------- |
| `status`   | `Pending`, `In Progress`, `Completed`       | `?status=Pending`          |
| `priority` | `Low`, `Medium`, `High`                     | `?priority=High`           |
| `search`   | Any text (case-insensitive title match)     | `?search=assignment`       |
| `sort`     | `latest`, `oldest`, `dueDate`               | `?sort=latest`             |

Parameters can be combined, e.g. `/api/tasks?status=Pending&priority=High&sort=latest`.

### Task fields

| Field         | Type   | Required | Notes                                        |
| ------------- | ------ | -------- | -------------------------------------------- |
| `title`       | String | Yes      | Trimmed                                      |
| `description` | String | No       | Defaults to `""`                             |
| `status`      | String | No       | `Pending` \| `In Progress` \| `Completed`. Default `Pending` |
| `priority`    | String | No       | `Low` \| `Medium` \| `High`. Default `Medium` |
| `dueDate`     | Date   | No       |                                              |
| `createdAt`   | Date   | Auto     | Set by Mongoose timestamps                   |
| `updatedAt`   | Date   | Auto     | Set by Mongoose timestamps                   |

## Example Requests

> The examples below use the live URL. For local development, replace `https://task-management-system-vvi1.onrender.com` with `http://localhost:5000`.

### Create a task

```bash
curl -X POST https://task-management-system-vvi1.onrender.com/api/tasks \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Complete Node.js Assignment",
    "description": "Build a REST API using Express",
    "priority": "High",
    "status": "Pending",
    "dueDate": "2026-12-10"
  }'
```

**Response `201 Created`**

```json
{
  "success": true,
  "message": "Task created successfully",
  "data": {
    "title": "Complete Node.js Assignment",
    "description": "Build a REST API using Express",
    "status": "Pending",
    "priority": "High",
    "dueDate": "2026-12-10T00:00:00.000Z",
    "_id": "6b1eae7f95ce9b4e66dfcadc",
    "createdAt": "2026-12-13T14:41:03.595Z",
    "updatedAt": "2026-12-13T14:41:03.595Z"
  }
}
```

### Get all tasks

```bash
curl https://task-management-system-vvi1.onrender.com/api/tasks
```

### Filter, search and sort

```bash
curl "https://task-management-system-vvi1.onrender.com/api/tasks?status=Pending"
curl "https://task-management-system-vvi1.onrender.com/api/tasks?priority=High"
curl "https://task-management-system-vvi1.onrender.com/api/tasks?search=assignment"
curl "https://task-management-system-vvi1.onrender.com/api/tasks?sort=dueDate"
```

### Update a task

```bash
curl -X PATCH https://task-management-system-vvi1.onrender.com/api/tasks/<task-id> \
  -H "Content-Type: application/json" \
  -d '{"status": "Completed"}'
```

### Delete a task

```bash
curl -X DELETE https://task-management-system-vvi1.onrender.com/api/tasks/<task-id>
```

### Task summary

```bash
curl https://task-management-system-vvi1.onrender.com/api/tasks/stats
```

**Response `200 OK`**

```json
{
  "success": true,
  "data": {
    "total": 3,
    "pending": 2,
    "inProgress": 0,
    "completed": 1
  }
}
```

## HTTP Status Codes

| Code  | Meaning                                             |
| ----- | --------------------------------------------------- |
| `200` | Successful request                                  |
| `201` | Resource created successfully                       |
| `400` | Invalid request / input (validation or invalid ID)  |
| `404` | Resource not found                                  |
| `500` | Internal server error                               |

## Postman Collection

An exported Postman collection covering every endpoint (including error cases) is included in the `postman/` folder.

1. Open Postman.
2. Click **Import** and select the files in `postman/`.
3. Select the **Task Management System** environment.
4. Run the requests, or use the **Collection Runner** to run them all.

The `Create Task` request automatically saves the new task's ID into the `taskId` variable, so the Get / Update / Delete requests work without editing them.

## Deployment (Render + MongoDB Atlas)

This project includes a `render.yaml` blueprint and a full step-by-step guide in **[DEPLOYMENT.md](DEPLOYMENT.md)**.

At a high level:

1. Push the code to a **public GitHub repository** (files at the repo root, so `package.json` is at the top).
2. Create a free **MongoDB Atlas** cluster and copy the `mongodb+srv://...` connection string.
3. On **Render**, create a **Web Service** from the public repository (or use the included `render.yaml`).
4. Set `MONGO_URI` to your Atlas connection string. Do not set `PORT` — Render provides it automatically.
5. Build command: `npm install` · Start command: `npm start`.
6. After deploying, add the live URL to the **Live API** section above.

## Screenshots

Postman screenshots of the live API are stored in [`screenshots/`](screenshots/).

| Create task (`201`) | Get all tasks (`200`) | Get task by id (`200`) |
| ------------------- | --------------------- | ---------------------- |
| ![Create task](screenshots/01-create.png) | ![Get all tasks](screenshots/02-get-all.png) | ![Get task by id](screenshots/03-get-by-id.png) |

| Update task (`200`) | Delete task (`200`) | Error response (`400`/`404`) |
| ------------------- | ------------------- | ---------------------------- |
| ![Update task](screenshots/04-update.png) | ![Delete task](screenshots/05-delete.png) | ![Error response](screenshots/06-error.png) |

## AI Usage Note

AI tools were used as a learning aid to debug the MongoDB Atlas connection and to explain the centralized error-handling and Mongoose patterns. All code was reviewed, tested, and is understood by the author, who can explain each part of the implementation.

## Author

- **Name:** Aradhana M
- **Course:** Full-Stack Web Development — Milestone 3

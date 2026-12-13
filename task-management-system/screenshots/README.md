# Screenshots

Screenshots of the API being tested in **Postman** against the live deployment:

> Base URL: `https://task-management-system-vvi1.onrender.com`

Save each screenshot in this folder using the **exact file names** below so the
images render correctly in the main [`README.md`](../README.md).

| File name | What to capture | Expected status |
| --------- | --------------- | --------------- |
| `01-create.png` | `POST /api/tasks` with a valid body | `201 Created` |
| `02-get-all.png` | `GET /api/tasks` | `200 OK` |
| `03-get-by-id.png` | `GET /api/tasks/:id` using the created task id | `200 OK` |
| `04-update.png` | `PATCH /api/tasks/:id` changing `status` to `completed` | `200 OK` |
| `05-delete.png` | `DELETE /api/tasks/:id` | `200 OK` |
| `06-error.png` | `GET /api/tasks/not-a-valid-id` (or a bad `?status=`) | `400 Bad Request` |

## Recommended run order

1. Open Postman and select the **Task Management System** collection + environment.
2. `POST /api/tasks` with:
   ```json
   {
     "title": "Prepare Milestone 3 demo",
     "description": "Walk through CRUD endpoints",
     "status": "pending",
     "priority": "high"
   }
   ```
   Screenshot the response (a `taskId` is saved automatically to the environment).
3. `GET /api/tasks` → screenshot.
4. `GET /api/tasks/{{taskId}}` → screenshot.
5. `PATCH /api/tasks/{{taskId}}` with `{ "status": "completed" }` → screenshot.
6. `DELETE /api/tasks/{{taskId}}` → screenshot.
7. Request `GET /api/tasks/not-a-valid-id` (or `GET /api/tasks?status=urgent`) → screenshot the `400`.

Tip: expand the **Response** pane so the status code and JSON body are both visible.

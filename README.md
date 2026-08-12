# DecodeLabs Project 3: Database Integration - Task Management System

A full-stack Task Management Application built to satisfy all requirements for **DecodeLabs Project 3 – Database Integration**.

This project demonstrates permanent data storage using MongoDB, Mongoose ODM, Express.js REST API backend, and a modern, responsive React.js frontend dashboard.

---

## 🌟 Features

- **Full-Stack Architecture**: Clean separation between React frontend and Express/Node.js backend.
- **MongoDB Integration**: Permanent database storage using Mongoose schemas and models (no `localStorage`).
- **Complete CRUD Operations**:
  - **Create**: Add new tasks with title, description, status, priority, and due date.
  - **Read**: Fetch all tasks from MongoDB, with real-time statistics counters and instant search/filtering.
  - **Update**: Edit existing task details or change status/priority.
  - **Delete**: Delete tasks from MongoDB with confirmation safety dialog.
- **Data Validation & Error Handling**: Robust client-side and server-side validation for empty fields, invalid object IDs, and enum values.
- **Zero-Config Database Fallback**: Connects seamlessly to local MongoDB instance or MongoDB Atlas. Includes an automatic embedded MongoDB fallback (`mongodb-memory-server`) for instant execution without manual database setup.
- **Modern Dashboard UI**: Built with glassmorphism card layouts, dark-mode color palette, reactive counters, search by title, and status/priority filters.

---

## 🛠️ Tech Stack

- **Frontend**: React.js (Vite), Axios, Lucide Icons, Vanilla CSS
- **Backend**: Node.js, Express.js, Mongoose, dotenv, CORS
- **Database**: MongoDB (via Mongoose ODM)

---

## 📁 Project Structure

```
decodelabs-project-3/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Header.jsx
│   │   │   ├── TaskStats.jsx
│   │   │   ├── TaskFilterBar.jsx
│   │   │   ├── TaskFormModal.jsx
│   │   │   ├── TaskCard.jsx
│   │   │   ├── TaskList.jsx
│   │   │   ├── DeleteConfirmModal.jsx
│   │   │   └── NotificationToast.jsx
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   └── taskController.js
│   ├── middleware/
│   │   ├── errorHandler.js
│   │   └── validateTask.js
│   ├── models/
│   │   └── Task.js
│   ├── routes/
│   │   └── taskRoutes.js
│   ├── .env
│   ├── server.js
│   └── package.json
├── README.md
└── .gitignore
```

---

## 🗄️ Database Schema

The `Task` model is defined in `backend/models/Task.js` using Mongoose:

| Field | Type | Options / Validation | Default |
| :--- | :--- | :--- | :--- |
| `id` / `_id` | ObjectId | Auto-generated MongoDB primary key | `auto` |
| `title` | String | `required`, `trim`, max length 100 | - |
| `description` | String | `trim` | `""` |
| `status` | String | `enum: ['Pending', 'In Progress', 'Completed']` | `'Pending'` |
| `priority` | String | `enum: ['Low', 'Medium', 'High']` | `'Medium'` |
| `dueDate` | Date | Valid date string or `null` | `null` |
| `createdAt` | Date | Auto-managed timestamp | `Date.now()` |
| `updatedAt` | Date | Auto-managed timestamp | `Date.now()` |

---

## 🌐 REST API Endpoints

Base URL: `http://localhost:5000/api/tasks`

| Method | Endpoint | Description | Request Body | Status Codes |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/tasks` | Fetch all tasks (supports query params: `search`, `status`, `priority`) | None | `200 OK` |
| `GET` | `/api/tasks/:id` | Fetch single task by MongoDB ObjectId | None | `200`, `400`, `404` |
| `POST` | `/api/tasks` | Create a new task | `{ title, description, status, priority, dueDate }` | `201`, `400` |
| `PUT` | `/api/tasks/:id` | Update an existing task | `{ title, description, status, priority, dueDate }` | `200`, `400`, `404` |
| `DELETE` | `/api/tasks/:id` | Delete task from MongoDB | None | `200`, `400`, `404` |

---

## ⚙️ Environment Variables

Backend environment variables are configured in `backend/.env`:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/decodelabs_task_manager
```

---

## 🚀 Installation & Running

### 1. Install Dependencies

**Backend:**
```bash
cd backend
npm install
```

**Frontend:**
```bash
cd ../frontend
npm install
```

### 2. Run Backend Server
```bash
cd backend
npm run dev
```
*(Server will start on `http://localhost:5000`)*

### 3. Run Frontend App
In a separate terminal:
```bash
cd frontend
npm run dev
```
*(Vite dev server will start on `http://localhost:5173`)*

---

## 🎯 Satisfaction of DecodeLabs Project 3 Requirements

1. **Database Schema**: Implemented using Mongoose Schema with strict validation (`title`, `description`, `status`, `priority`, `dueDate`, `timestamps`).
2. **Backend Database Connection**: Connected via Mongoose in `backend/config/db.js` using environment variables (`MONGO_URI`). Includes fallback support.
3. **Permanent Data Storage**: Tasks are saved to and fetched directly from MongoDB.
4. **Complete CRUD**:
   - `POST /api/tasks` creates records in MongoDB.
   - `GET /api/tasks` retrieves records from MongoDB.
   - `PUT /api/tasks/:id` updates records in MongoDB.
   - `DELETE /api/tasks/:id` removes records from MongoDB.
5. **Validation & Error Handling**: Express middleware checks empty fields (400), invalid ObjectIds (400), nonexistent tasks (404), and database errors (500).
6. **Frontend Dashboard**: Responsive React UI with header, counters, task cards, search by title, filters by status and priority, loading spinners, empty states, and toast notifications.

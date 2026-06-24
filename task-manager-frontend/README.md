# Task Manager Web Application

A full-stack **Task Manager Application** built using the **MERN Stack (MongoDB, Express.js, React.js, Node.js)**.

This application allows users to register, login, and manage their daily tasks securely.

---

## 🚀 Features

- User Authentication (Register/Login)
- JWT based secure authentication
- Password encryption using bcrypt
- Create new tasks
- View all tasks
- Update tasks
- Delete tasks
- Mark tasks as completed
- Protected routes
- Responsive UI
- REST API integration

---

## 📸 Screenshots

### Login Page

![Login Page](./screenshots/login.png)

### Register Page

![Register Page](./screenshots/register.png)

### Dashboard

![Dashboard](./screenshots/dashboard.png)

---

# 🛠️ Tech Stack

## Frontend

- React.js
- Vite
- React Router DOM
- Axios
- CSS

## Backend

- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- bcrypt.js

## Tools

- Git
- GitHub
- VS Code
- Postman

---

# 📁 Project Structure

```
task-manager
│
├── task-manager-frontend
│   ├── src
│   │   ├── components
│   │   ├── pages
│   │   ├── services
│   │   └── App.jsx
│   │
│   └── package.json
│
├── task-manager-backend
│   ├── controllers
│   ├── models
│   ├── routes
│   ├── middleware
│   ├── server.js
│   └── package.json
│
├── screenshots
│   ├── login.png
│   ├── register.png
│   └── dashboard.png
│
└── README.md
```

---

# ⚙️ Installation & Setup

## Clone Repository

```bash
git clone <your-github-repository-url>
```

Go inside project folder:

```bash
cd task-manager
```

---

# Backend Setup

Open terminal:

```bash
cd task-manager-backend
```

Install dependencies:

```bash
npm install
```

Create `.env` file:

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_secret_key
```

Run backend:

```bash
npm run dev
```

Backend runs on:

```
http://localhost:5000
```

---

# Frontend Setup

Open another terminal:

```bash
cd task-manager-frontend
```

Install dependencies:

```bash
npm install
```

Create `.env` file:

```env
VITE_API_URL=http://localhost:5000
```

Run frontend:

```bash
npm run dev
```

Frontend runs on:

```
http://localhost:5173
```

---

# 🔐 Authentication Flow

1. User registers an account
2. Password is encrypted using bcrypt
3. User logs in
4. Backend generates JWT token
5. Token is used for protected task operations

---

# 📌 API Endpoints

## Authentication

### Register User

```
POST /api/auth/register
```

### Login User

```
POST /api/auth/login
```

---

## Tasks

### Get Tasks

```
GET /api/tasks
```

### Create Task

```
POST /api/tasks
```

### Update Task

```
PUT /api/tasks/:id
```

### Delete Task

```
DELETE /api/tasks/:id
```

---

# 🔒 Environment Variables

The following files are ignored:

```
.env
node_modules
```

Sensitive information is not uploaded to GitHub.

---

# 🚀 Future Improvements

- Add task priority
- Add due dates
- Add reminders
- Add dark mode
- Deploy application
- Add email verification

---

# 👩‍💻 Author

**Manshi Rai**

MERN Stack Developer

---

# 📄 License

This project is created for learning and internship purposes.
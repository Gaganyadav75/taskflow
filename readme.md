# 🚀 TaskFlow

**TaskFlow** is a modern, full-stack task management application built with the MERN stack.

## ✨ Features
- JWT-based authentication
- Task CRUD operations
- Task filtering by status and priority
- Dashboard with task statistics
- Responsive UI with TailwindCSS
- Client-side and server-side validation

## 🛠️ Tech Stack
- Frontend: React (Vite), TailwindCSS, Axios, Context API
- Backend: Node.js, Express.js
- Database: MongoDB, Mongoose
- Security: JWT, Bcrypt, Express-Validator

## 🚀 Installation & Setup

### Backend
```bash
cd backend
npm install
cp .env.example .env
npm run dev
```
#### .env
```bash
PORT=5000
MONGODB_URI=mongodb://localhost:27017/scalable-webapp
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRE=7d
NODE_ENV=development
```
Backend runs on http://localhost:5000


### Frontend
```bash
cd frontend
npm install
npm run dev
```
#### .env
```bash
VITE_API_URL=http://localhost:5000/api
```

Frontend runs on http://localhost:3000
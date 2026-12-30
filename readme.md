# Student Management System

# Backend URL (render)
https://student-management-backend-zw6x.onrender.com

# Frontend URL (vercel)
https://fsd3-project-red.vercel.app/

# Github repo link
https://github.com/aarohi001g/fsd3-project


A full-stack web application for managing student records, built using React, Node.js, Express.js, and MongoDB.

## Live Demo

- **Frontend:** `ADD_YOUR_VERCEL_FRONTEND_URL_HERE`
- **Backend API:** https://student-management-backend-zw6x.onrender.com/

## Tech Stack

**Frontend**
- React.js
- Vite
- JavaScript
- CSS

**Backend**
- Node.js
- Express.js
- REST API

**Database**
- MongoDB
- Mongoose

**Deployment**
- Frontend: Vercel
- Backend: Render
- Version Control: GitHub

## Features

- Student dashboard
- Add new student records
- View student details
- Manage student information
- MongoDB database integration
- REST API integration
- Responsive user interface

## Project Structure

```text
fsd3-project/
│
├── backend/
│   ├── config/
│   ├── models/
│   ├── routes/
│   ├── app.js
│   └── package.json
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── index.html
│
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/aarohi001g/fsd3-project.git
cd fsd3-project
```

### 2. Setup Backend

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder:

```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
```

Start the backend:

```bash
npm run dev
```

### 3. Setup Frontend

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the frontend folder:

```env
VITE_API_BASE_URL=http://localhost:5000/api
```

Start the frontend:

```bash
npm run dev
```

## Environment Variables

| Variable | Description |
|---|---|
| MONGO_URI | MongoDB connection string |
| PORT | Backend server port |
| VITE_API_BASE_URL | Backend API base URL |

**Note:** Never upload `.env` files or database credentials to GitHub.

## Author

**Aarohi Gupta, 2500320100009**

GitHub: https://github.com/aarohi001g
:::
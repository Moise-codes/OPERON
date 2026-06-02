<h1 align="center">✨ Operon ✨</h1>

![Demo App](/frontend/public/screenshot-for-readme.png)

✨ Highlights

- 🛒 Operon Product Store
- 🧰 REST API with Node.js & Express
- 🗄️ PostgreSQL Database Integration
- 🧬 Drizzle ORM for type-safe database queries
- 🟦 TypeScript Powered API
- ⚛️ Modern React Frontend
- 🎨 Beautiful UI with Tailwind CSS & DaisyUI
- ⚡ Data Fetching & Caching using TanStack Query
- 🔄 End-to-End API ↔ Frontend Integration
- 🧠 Clean Project Structure & Best Practices
- 🧪 Hands-on Learning by Building (not just theory)
- 🚀 Production Deployment with Live URL
- 📎 Resume-Ready Project
- 💸 100% Free Tools & Setup
- 📂 Free & Open-Source Code

---

## 🧪 .env Setup

Create a `.env` file in the folder shown for each side of the app. The backend reads its variables from `backend/.env`, and the frontend reads its variables from `frontend/.env`.

You can also copy the example files:

- `backend/.env.example` → `backend/.env`
- `frontend/.env.example` → `frontend/.env`

### Backend (`/backend`)

```bash
PORT=3000
DATABASE_URL=<YOUR_DB_URL>
NODE_ENV=development

CLERK_PUBLISHABLE_KEY=<YOUR_CLERK_PUBLISHABLE_KEY>
CLERK_SECRET_KEY=<YOUR_CLERK_SECRET_KEY>

FRONTEND_URL=http://localhost:5173
```

### Frontend (`/frontend`)

```bash
VITE_CLERK_PUBLISHABLE_KEY=<YOUR_CLERK_PUBLISHABLE_KEY>

VITE_API_URL=http://localhost:3000/api

```

---

## 🔧 Run the Backend

```bash

cd backend
npm install
npm run dev
```

---

## 🔧 Run the Frontend

```
bash
cd frontend
npm install
npm run dev
```

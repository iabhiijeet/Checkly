# Checkly

A full-stack todo app. An Express + MongoDB API handles accounts and todos, and a React frontend provides the pages.

## Stack

**Backend** (`backend/`): Node.js, Express 5, TypeScript run directly with Node's `--experimental-strip-types` flag (no build step), Mongoose 9 / MongoDB, `bcrypt` for password hashing, `jsonwebtoken` for tokens, `zod` for request validation, `cookie-parser`, `cors`, `dotenv`.

**Frontend** (`frontend/`): React 19, Vite 7, TypeScript, Tailwind CSS 4, `react-router-dom` 7, `axios`, `react-hot-toast`.

## Layout

```
backend/
  index.ts                     Express app: middleware, CORS, DB connect, route mounting
  lib/db.ts                    Mongoose connection (DATABASE_URL)
  model/user.model.ts          User schema (username, email, password, token)
  model/todo.model.ts          Todo schema (text, completed, user ref)
  controller/user.controller.ts  register / login / logout, zod validation, bcrypt, JWT cookie
  controller/todo.controller.ts  create / fetch / update / delete, scoped to req.user
  routes/user.route.ts         /auth routes
  routes/todo.router.ts        /todo routes (all behind auth middleware)
  middleware/user.middleware.ts  Reads the `token` cookie, verifies the JWT, loads the user

frontend/
  src/main.tsx                 Entry point, wraps App in BrowserRouter
  src/App.tsx                  Routes: / Landing, /todo Home, /login, /register, * 404
  src/pages/Landing.tsx        Marketing page with login/register links
  src/pages/Register.tsx       Sign-up form
  src/pages/Login.tsx          Sign-in form, stores the returned token in localStorage
  src/pages/Home.tsx           Todo list: fetch, create, toggle, delete
  src/pages/PageNotFound.tsx   404 page
  vercel.json                  Rewrites every path to index.html for client-side routing
```

## API

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/` | Health-ish check, returns `hello!` |
| POST | `/auth/register` | username, email, password. Hashes the password, sets the `token` cookie |
| POST | `/auth/login` | email, password. Sets the `token` cookie and returns the token |
| GET | `/auth/logout` | Clears the `token` cookie |
| POST | `/todo/create` | Auth required |
| GET | `/todo/fetch` | Auth required, returns the caller's todos |
| PUT | `/todo/update/:id` | Auth required |
| DELETE | `/todo/delete/:id` | Auth required |

Auth is a JWT signed with `JWT_SECRET`, sent as an httpOnly `token` cookie (7-day max age, `secure`, `sameSite: "none"`). The `authenticate` middleware reads that cookie, verifies the token and attaches the user to the request.

## Running locally

### Backend

```bash
cd backend
npm install
npm run dev          # node --experimental-strip-types index.ts
```

Create a `backend/.env` first (it is gitignored):

```
PORT=3000
DATABASE_URL=mongodb://...      # MongoDB connection string
JWT_SECRET=some_long_secret
JWT_EXPIRY=7d
FRONTEND_URL=http://localhost:5173
```

`FRONTEND_URL` is the CORS origin the API allows; the frontend calls the API with `withCredentials: true`, so the origin has to match for cookies to work.

### Frontend

```bash
cd frontend
npm install
npm run dev          # Vite dev server
```

The API base URL is hardcoded as `api_url` at the top of the page components in `frontend/src/pages/`. Point it at your own backend instance if you are not using the one it currently references.

Other frontend scripts: `npm run build` (`tsc -b && vite build`), `npm run preview`, `npm run lint`.

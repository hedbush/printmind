# PrintMind

A web app built with React (frontend) and Node.js/Express (backend).

---

## Project Structure

```
printmind/
├── frontend/   # React website (Vite + TypeScript)
└── backend/    # Node.js API server (Express + TypeScript)
```

---

## Prerequisites

Make sure you have the following installed before getting started:

- [Node.js](https://nodejs.org/) version 18 or higher
- npm (comes bundled with Node.js)

To check your versions, run:

```bash
node -v
npm -v
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/hedbush/printmind.git
cd printmind
```

### 2. Install dependencies

Run this once from the root folder — it installs everything for both frontend and backend:

```bash
npm install
```

### 3. Set up environment variables

The backend uses a `.env` file for configuration. Create one from the example:

```bash
cp backend/.env.example backend/.env
```

You can leave the defaults as-is for local development.

### 4. Start the development servers

Open **two terminal windows** and run one command in each:

**Terminal 1 — Frontend:**
```bash
npm run dev:frontend
```
Opens the React app at [http://localhost:3000](http://localhost:3000)

**Terminal 2 — Backend:**
```bash
npm run dev:backend
```
Starts the API server at [http://localhost:4000](http://localhost:4000)

To verify the backend is running, visit: [http://localhost:4000/api/health](http://localhost:4000/api/health)

---

## Available Commands

Run these from the root folder:

| Command | Description |
|---|---|
| `npm run dev:frontend` | Start the frontend dev server |
| `npm run dev:backend` | Start the backend dev server |
| `npm run build:frontend` | Build the frontend for production |
| `npm run build:backend` | Build the backend for production |
| `npm run lint` | Run ESLint across frontend and backend |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, TypeScript |
| Backend | Node.js, Express, TypeScript |
| Dev tooling | ESLint, Prettier, tsx |
| Version control | Git, GitHub |

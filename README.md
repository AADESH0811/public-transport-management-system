# TransitFlow

TransitFlow is a mobile-first public transport booking application.

## Stack

- Frontend: React + Vite + TypeScript
- Backend: FastAPI + PostgreSQL

## Main folders

- `src/`: frontend application
- `backend/`: Python API and PostgreSQL setup

## Run locally

Install Python dependencies:

```powershell
python -m pip install -r requirements.txt
```

Install frontend dependencies:

```powershell
npm.cmd install
```

Set the database connection:

```powershell
$env:DATABASE_URL="postgresql://USER:PASSWORD@HOST:5432/DATABASE"
```

Start the Python backend:

```powershell
npm.cmd run server
```

In another terminal, start the frontend:

```powershell
npm.cmd run dev -- --host
```

## URLs

- Frontend: `http://localhost:5173`
- Backend health: `http://localhost:3001/api/health`

## Render

- Create a Render PostgreSQL database
- Connect its `DATABASE_URL` to the web service environment
- Deploy this repo as a Python web service using `render.yaml`

## Demo login

- Email: `rider@citymove.com`
- Password: `demo123`

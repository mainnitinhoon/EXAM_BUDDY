# Exam Buddy - Upload Readiness Plan

## Information gathered
- Repo root contains: backend/, frontend/, docker-compose.yml, README.md, .gitignore.
- Backend uses FastAPI + SQLAlchemy; `backend/database.py` loads `DATABASE_URL` from `.env`.
- Frontend is Vite + React + TS; `import.meta.env.VITE_API_BASE_URL` used in hooks.
- docker-compose.yml builds both backend and frontend and runs them with DB (Postgres).
- There is no explicit root README guidance for Docker usage across both services.

## Edit plan
1. Add missing `.env.example` files:
   - `backend/.env.example`
   - `frontend/.env.example`
   - (optionally) root `.env.example` for docker-compose.
2. Update root `README.md` with a clear Docker-based “Getting Started” section, including required env vars.
3. Ensure GitHub upload safety:
   - Confirm secrets are not committed (no `.env` present, and repo search found no obvious secrets).
   - Ensure generated artifacts are ignored (already covered by .gitignore).
4. Create a short `CONTRIBUTING`-style section for local setup/testing commands.

## Followup steps
- User creates GitHub repo.
- User runs `git init`, `git remote add origin ...`, `git add .`, `git commit`, `git push -u origin main` (or master) to upload.
- User validates by running locally: `docker compose up --build`.



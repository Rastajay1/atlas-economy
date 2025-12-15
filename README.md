# Atlas Economy - Starter Scaffold

This is a starter scaffold for Atlas Economy: a persistent multiplayer economy backend + frontend.

Included:
- server: Express + TypeScript + Prisma
- web: React + Vite (TypeScript)
- docker-compose: Postgres, Redis (placeholder), API, Web

Quick start (local dev)
1. Copy .env files:
   - server/.env from server/.env.example
   - web/.env (optional)
2. Start services with Docker Compose (recommended):
   - docker-compose up --build
3. In the `server` container / folder, run Prisma migration & seed (if not done by container):
   - npx prisma generate
   - npx prisma migrate dev --name init
   - node prisma/seed.js   (or `ts-node prisma/seed.ts` if running locally)
4. Open the frontend:
   - http://localhost:5173

Or run locally without Docker:
- In `server`:
  - npm install
  - npm run dev
- In `web`:
  - npm install
  - npm run dev

Basic endpoints
- POST /api/auth/register  { email, password }
- POST /api/auth/login     { email, password }
- (JWT on Authorization: Bearer <token>)

Notes
- Replace JWT_SECRET in server/.env with a strong secret
- Postgres connection via DATABASE_URL in server/.env

This is a minimal starting point. Next I recommend implementing:
- more robust validation & error handling
- refresh tokens / email verification
- company CRUD, resource/recipe models, production tick worker, market/order matching
- tests and CI

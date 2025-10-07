# EduConsult

Education consulting platform — students can reach out to teachers for consultation or mentorship (LMS-style).

This repository contains a React client (`/client`) and an Express/MongoDB server (`/server`).

## Quick overview

- Client: React app (Create React App) in `client/`.
- Server: Node/Express API in `server/` using Mongoose to talk to MongoDB.
- Realtime chat via Socket.IO; payments via Razorpay; email via Nodemailer.

## Prerequisites

- Node.js (v18+ recommended)
- npm
- MongoDB (local or Atlas)

## Run locally (Windows PowerShell)

Open two terminals (one for server, one for client).

Server:

```powershell
cd "d:\webArclight projects\EduConsult\server"
npm install
Copy-Item .env.example .env
# then fill in .env with your values and run:
npm run dev
```

Client:

```powershell
cd "d:\webArclight projects\EduConsult\client"
npm install
npm run dev
```

The client proxy in `client/package.json` is set to `http://localhost:5001` by default — change the server `PORT` in `.env` if necessary.

## Environment variables

See `server/.env.example` for the variables the server expects. Never commit real secrets to the repo.

## Useful scripts

- Server: `npm run dev` (nodemon), `npm start` (node)
- Client: `npm run dev` / `npm start` (react-scripts)

## Next improvements (suggested)

- Add a root `docker-compose.yml` to spin up MongoDB, server and client for easier local development.
- Add CI (GitHub Actions) for linting, tests and build.
- Add API documentation (Swagger/OpenAPI) for the server.
- Add a `.env.example` and enforce `env` validation (e.g., using joi or zod) at server start.

If you'd like, I can:

- add Dockerfiles and a compose file,
- scaffold API docs,
- add a `server/.env.example` (I already added one), or
- implement a specific feature (authentication, bookings, payments, chat wiring, etc.).

Tell me which of those you'd like me to do next.

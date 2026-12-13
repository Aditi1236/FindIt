# FindIt — Smart Campus Lost & Found

FindIt is a full-stack campus lost-and-found portal. Students can report lost or found items, browse and filter listings, submit ownership claims, and track claim status. Administrators review claims and manage listings and users.

## Features

- Student registration, sign-in, profile updates, and password changes
- Lost and found item reports with optional photos
- Search and filters for item name, category, type, location, date, and status
- Shareable browse URLs that preserve search terms, filters, and pagination
- Ownership claims with private identifying details
- Student claim tracking and administrator claim review
- Administrator dashboards for users, listings, claims, and statistics
- Role-based access, ownership checks, validation, rate limiting, and image checks

## Technology

- Frontend: React 18, Vite, React Router, Axios
- Backend: Node.js, Express, JWT authentication, bcryptjs, Multer
- Database: MongoDB with Mongoose

## Repository layout

```text
client/   React application
server/   Express API, models, controllers, and routes
render.yaml  Render Blueprint for the combined web service
```

## Run locally

Requirements are Node.js 18 or newer and access to MongoDB.

1. Install server packages with `cd server` and `npm install`.
2. Copy `server/.env.example` to `server/.env` and set `MONGO_URI` and a strong, private `JWT_SECRET`. Configure an administrator password before running the seed script.
3. From `server/`, run `npm run dev` to start the API on port 5000.
4. In another terminal, run `cd client` and `npm install`.
5. Copy `client/.env.example` to `client/.env` if needed. Set `VITE_API_URL=http://localhost:5000/api` for local development.
6. Run `npm run dev` from `client/` and open the URL printed by Vite.

Optional seed commands, run from `server/` after configuring the database, are `npm run seed` and `npm run seed:items`.

## API overview

The API base path is `/api`. `GET /api/health` provides a health check. Main route groups are `/api/auth`, `/api/items`, `/api/claims`, `/api/admin`, and `/api/images`. Authenticated requests use `Authorization: Bearer <token>`.

## Deploy on Render

The root `render.yaml` defines one web service that builds the client and server, then serves the React build from Express. Create a Blueprint from this repository and configure `MONGO_URI` in Render. The Blueprint generates `JWT_SECRET` and uses database-backed image storage for persistent uploads. Render builds the client with development dependencies so Vite is available during the production build.

The frontend uses `/api` in production, so the client and API share the service domain. Do not commit real credentials. Use the provided `.env.example` files as templates and keep actual `.env` files private.

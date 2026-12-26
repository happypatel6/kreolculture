# Kreol Culture

React frontend and Express/MongoDB API for browsing community stories.

## Requirements

- Node.js and npm
- MongoDB

## Run locally

1. Start the API:

   ```powershell
   cd server
   if (-not (Test-Path .env)) { Copy-Item .env.example .env }
   # Set MONGODB_URI in .env to your MongoDB connection string.
   npm install
   npm run dev
   ```

2. In another terminal, start the frontend:

   ```powershell
   cd client
   npm install
   npm start
   ```

The frontend uses `http://localhost:5000/api` by default. Set
`REACT_APP_API_URL` in `client/.env.local` to use a different API base URL
(including the `/api` path).

## Story API

- `GET /api/stories` — list stories, newest first.
- `GET /api/stories/:id` — retrieve one story.

Stories contain a required `title` and `content`, with optional `summary` and
`author` fields.

# My WhatBot

A full-stack WhatsApp Automation Dashboard built with React, TypeScript, Tailwind CSS, Node.js, Express, PostgreSQL, Prisma, Socket.io, and whatsapp-web.js.

## Project structure

- `backend/` — Express API, PostgreSQL database via Prisma, WhatsApp client management, campaign scheduler, real-time socket updates.
- `frontend/` — React + TypeScript dashboard with Tailwind CSS, routing, WhatsApp client manager, contacts, campaigns, history, and group extractor.

## Setup

### Backend

1. Open a terminal and navigate to `backend/`
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the backend:
   ```bash
   npm start
   ```
4. Backend runs on `http://localhost:3001`

### Frontend

1. Open a second terminal and navigate to `frontend/`
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the frontend:
   ```bash
   npm run dev
   ```
4. Frontend runs on `http://localhost:3000`

## Notes

- WhatsApp clients use `whatsapp-web.js` with `LocalAuth` to persist session state in `backend/sessions/`.
- Data is stored in **PostgreSQL** via Prisma ORM.
- Real-time updates are delivered using Socket.io.
- Campaigns respect configurable delays and continue on errors while logging failures.
- CSV imports use `name,phone` columns.

## Important

- Make sure your machine supports `whatsapp-web.js` dependencies and Puppeteer.
- A PostgreSQL database is required for the database layer. Configure your `DATABASE_URL` in `backend/.env`.
- 

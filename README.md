# FlowPay — Peer-to-Peer Digital Wallet

A full-stack peer-to-peer payment web application built with the MERN stack, featuring JWT authentication, schema validation with Zod, and atomic MongoDB transactions for safe money transfers.

## Tech Stack
- **Frontend:** React, Vite, Tailwind CSS, React Router, Axios
- **Backend:** Node.js, Express.js, MongoDB, Mongoose
- **Auth & Validation:** JSON Web Tokens (JWT), Zod

## Key Features
- **User Authentication:** Secure signup and signin with JWT-based session handling and protected routes.
- **Dashboard & Balance Tracking:** Real-time wallet balance display and user directory search (`/bulk`).
- **Atomic Money Transfers:** Peer-to-peer fund transfers backed by Mongoose sessions/transactions to prevent partial updates or race conditions.

## Project Structure
```text
FlowPay/
├── Backend/        # Express REST API, Mongoose models, JWT middleware, transfer routes
└── Frontend/       # React + Vite client UI and reusable components

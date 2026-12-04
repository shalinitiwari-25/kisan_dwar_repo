# Kisan Dwar – Smart Mandi Portal

A mobile-first PWA that helps farmers book a Mandi slot, track their place in the queue, and get paid, while Mandi officers verify farmers and manage the gate.

## Features
- **Farmers:** book a slot, get a QR token, live queue position, booking history, cancel booking, payment status
- **Farmer profile:** Kisan ID, land and bank details, document upload (Aadhaar, Kisan ID and more)
- **Officers:** gate verification, queue manager, verify or reject farmer documents
- **Government:** district monitoring and centre management
- **Languages:** English plus six Indian languages (Bhashini), with voice "Listen" and the KisanBot assistant
- **Security:** role-based access, login rate limiting, restricted CORS, demo mode switch

## Tech stack
React + Vite (PWA) · Node.js + Express · MongoDB Atlas · Deployed on Vercel (client) and Render (server)

## Run locally
```bash
# 1. Server
cd server
cp .env.example .env     # fill in MONGO_URI and JWT_SECRET
npm install && npm start

# 2. Client (new terminal)
cd client
cp .env.example .env     # VITE_API_BASE_URL=/api
npm install && npm run dev
```

## Demo accounts (password: `password123`)
| Role | Phone |
|---|---|
| Farmer | 9876543210 |
| Officer | 9876500001 |
| Government | 9876500002 |

## Environment variables
See `server/.env.example` and `client/.env.example`. Never commit real `.env` files.

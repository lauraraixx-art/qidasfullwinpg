# QIDAS SOCIAL — Frontend

Public customer-facing Next.js application for QIDAS SOCIAL.

## Run locally
1. Install Node.js 20+
2. Copy `.env.example` to `.env.local` and set `NEXT_PUBLIC_API_URL` to the backend API URL.
3. Run `npm install` then `npm run dev`.

## Deploy
Deploy as a Render Web Service using Node, build command `npm install && npm run build`, start command `npm start`. Set `NEXT_PUBLIC_API_URL` to the deployed backend URL plus `/api`.

The homepage is implemented. Customer account, checkout, SMS and eSIM flows are being connected to the private backend; do not accept payments until backend credentials and provider integrations are configured and tested.

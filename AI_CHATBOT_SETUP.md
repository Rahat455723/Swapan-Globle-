# SWAPAN Global — AI Chatbot Edition

## What was added
- Floating "Ask SWAPAN AI" chatbot on the website.
- Real AI API integration through a server-side Node.js endpoint.
- API key is kept on the server and is NOT exposed to browser JavaScript.
- Service-specific system prompt for SWAPAN Global.
- Quick actions for quote, services, and maintenance.

## Run locally
1. Install Node.js 18+.
2. Open a terminal in `server/`.
3. Run:
   npm install
4. Copy `.env.example` to `.env`.
5. Put your API key in `.env`:
   OPENAI_API_KEY=your_key_here
6. Start:
   npm start
7. Open the website. If the API server runs on a different host/port, set:
   `window.SWAPAN_AI_API = "http://localhost:3000";`
   before the chatbot script loads.

## Production
Deploy the `server/` directory to a Node.js-compatible backend and set the
OPENAI_API_KEY environment variable there. Do not put the API key in HTML,
JavaScript, Git, or any public static asset.

## Important
The supplied website assets and project images are retained. No API key is included
in this package.

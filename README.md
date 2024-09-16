# Llama Microservice (Node.js)

A lightweight Express-based microservice intended to proxy or integrate with LLM endpoints (e.g., for chat or completion features).

- Node.js 18+
- Express, Axios, CORS

## Setup
```bash
npm install
```

## Run
```bash
node index.js
# or during development
npx nodemon index.js
```

## Configuration
- Adjust any service URLs/keys within `index.js` (or environment variables if used).

## Endpoints
- See `index.js` for available routes and expected payloads.

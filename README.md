# Cercas e Cia Refer API

Express API that receives contact-form submissions for the Cercas e Cia Refer website and sends them by SMTP.

Live service: https://cercas-cia-website-backend.vercel.app

## Screenshot

TODO: add a screenshot or request example image if you want one on the repo page.

## Features

- `GET /` returns a running message
- `POST /email` sends the contact form

## Tech Stack

- Node.js, Express 5
- Nodemailer
- CORS, Morgan, dotenv

## Getting Started

```bash
npm install
npm start
```

For reload during development:

```bash
npm run dev
```

`server.js` listens on port 3000. SMTP settings are currently in `controllers/EmailController.js`. Move those values to environment variables before sharing the repo as a portfolio piece.

## Project Status

The API is deployed on Vercel and is called by `cercaseciarefer.com.br-frontend`.

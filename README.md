# PulseWorks AI Backend

Express API and Socket.IO server for PulseWorks AI.

## Requirements

- Node.js 20 or later
- npm
- MongoDB local or MongoDB Atlas

## Setup

```bash
cd backend
npm install
```

Create a `.env` file in this folder using the values below:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/pulseworks_ai
JWT_SECRET=replace_with_a_long_random_secret
CLIENT_URL=http://localhost:5173
COOKIE_SECURE=false

# Optional
GEMINI_API_KEY=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

For MongoDB Atlas, replace `MONGO_URI` with your Atlas connection string.

## Run

```bash
npm run dev
```

The API runs at `http://localhost:5000`.

## Scripts

- `npm run dev` - Start the server with Nodemon.
- `npm start` - Start the server with Node.js.

## Environment and Security

- Never commit `.env` or real API keys.
- Use a long random value for `JWT_SECRET`.
- Set `COOKIE_SECURE=true` when serving the API over HTTPS in production.

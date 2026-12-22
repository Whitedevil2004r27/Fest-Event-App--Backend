# Fest-Event-App--Backend

Backend API for the Fest-book fest/event booking platform, built with Express and MongoDB (Mongoose).

## API Routes

- `/api/events` — event routes (`routes/eventRoutes.js`)
- `/api/customer` — customer auth routes (`routes/authRoute.js`)
- `/api/organiserdetails` — organiser details (`routes/organiserdetails.js`)

Models: `User`, `eventModel`, `organiserdetails`. Auth uses bcrypt password hashing and JSON Web Tokens.

## Tech Stack

- Node.js, Express 4, Mongoose 8 (MongoDB), bcrypt, jsonwebtoken, CORS, dotenv

## Getting Started

```bash
npm install
```

Create a `.env` file with your MongoDB connection string:

```
MONGO_URI=<your MongoDB URI>
PORT=5000
```

Then start the server:

```bash
node server.js
```

The API runs on http://localhost:5000 by default.

## Related

Frontend: [Fest-Event-App-Frontend](https://github.com/Whitedevil2004r27/Fest-Event-App-Frontend)

## Author

Ravi kumar J — Front-End Developer

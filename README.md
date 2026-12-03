# Hotel Booking System

A hotel-booking web application with room browsing, user accounts, reservations, payments, and an admin dashboard.

## Live app

[Open Hotel Booking System](https://hotel-booking-web-yylo.onrender.com/)

## Tech stack

- React frontend
- Express and Node.js API
- MongoDB with Mongoose
- JWT authentication
- Stripe payments
- Docker Compose for local deployment

## Run locally with Docker

Create `server/.env` with your own credentials:

```env
MONGO_URL=mongodb+srv://<username>:<url-encoded-password>@<cluster-host>/<database>
JWT_SECRET_KEY=<long-random-secret>
STRIPE_SECRET_KEY=<stripe-secret-key>
```

Keep this file private; it is excluded from Git. Then, from the repository root, run:

```powershell
docker compose up --build -d
```

Open [http://localhost:8080](http://localhost:8080). For more deployment details, see [DOCKER.md](./DOCKER.md).

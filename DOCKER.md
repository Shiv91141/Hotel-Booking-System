# Docker deployment

This runs the React frontend and Express API in Docker Compose. MongoDB remains on MongoDB Atlas.

## Requirements

- Docker with the Compose plugin
- A `server/.env` file containing:

  ```env
  MONGO_URL=mongodb+srv://<username>:<url-encoded-password>@<cluster-host>/<database>
  JWT_SECRET_KEY=<long-random-secret>
  STRIPE_SECRET_KEY=<stripe-secret-key>
  ```

Keep `server/.env` private and do not commit it. The API container receives these settings at runtime; they are not copied into the image. `STRIPE_SECRET_KEY` is required by the existing booking controller. Configure Atlas Network Access to allow connections from the deployment host.

## Start

From the repository root:

```powershell
docker compose up --build -d
```

Open `http://localhost:8080`. To use another host port, set `APP_PORT` before starting Compose, for example `$env:APP_PORT = "80"`.

For a separately deployed client Docker service, set its `API_UPSTREAM` environment variable to your API origin (for example, `https://hotel-booking-nlo9.onrender.com`). The Compose setup uses `http://api:5000` automatically.

View logs with `docker compose logs -f`; stop the services with `docker compose down`.

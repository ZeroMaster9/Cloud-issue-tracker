# Cloud Issue Tracker

A full-stack issue tracker: report technical issues, set a priority, and track them from Open to Resolved. The frontend and the API are both deployed and live.

**Live app:** https://cloud-issue-tracker-frontend-theta.vercel.app
**Live API:** https://cloud-issue-tracker-five.vercel.app (try `/api/health` or `/api/issues`)

<img width="1280" height="720" alt="Cloud Issue Tracker screenshot" src="https://github.com/user-attachments/assets/f36527c0-6750-4f1b-b548-7e42f4b16cf2" />

## Features

- Create issues with a title, description and priority (Low, Medium, High)
- List all issues and a live total count
- Move an issue from Open to Resolved
- Input validation on every write, with one consistent JSON error shape
- CORS locked to known frontend origins
- One Express codebase that runs in four places: your PC, Vercel, AWS Lambda behind API Gateway, and a local AWS emulator (Floci)
- Storage is swappable without touching routes or controllers: local JSON file, Neon Postgres, or DynamoDB

<img width="1280" height="720" alt="Cloud Issue Tracker screenshot" src="https://github.com/user-attachments/assets/0419bb4e-3fd3-49a5-9130-db9097d559b8" />

## Stack

- **Backend:** Node.js, Express 5, serverless-http, AWS SDK v3 (DynamoDB), @neondatabase/serverless
- **Frontend:** plain HTML, CSS and JavaScript, no framework
- **Database:** Neon Postgres in production (JSON file for local dev, DynamoDB on AWS)
- **Hosting:** Vercel (frontend and API as serverless functions), with an AWS Lambda + API Gateway + S3 deployment path

## API

Base URL: `/api`. Every error returns the same shape: `{ "error": { "code", "message" } }`.

| Method | Path | What it does | Returns |
|---|---|---|---|
| GET | `/api/health` | Deployment check, no database touched | `{ status, environment, runtime }` |
| GET | `/api/issues` | List all issues, oldest first | `200` JSON array (empty array when none) |
| GET | `/api/issues/count` | Total number of issues | `200` `{ "count": n }` |
| POST | `/api/issues` | Create an issue | `201` with the created issue |
| PATCH | `/api/issues/:id/status` | Set status to Open or Resolved | `200` with the updated issue, `404` if unknown id |

Create body:

```json
{
  "title": "Projector not detected",
  "description": "Laptop cannot detect the classroom projector.",
  "priority": "Medium"
}
```

Rules: title 3-100 characters, description 5-500, priority must be Low, Medium or High. New issues start as Open. The full contract with examples is in [docs/api-contract.md](docs/api-contract.md).

## Run it locally

You need Node.js 18+.

**1. Backend**

```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

The API is now on http://localhost:3000. With an empty `.env`, issues are stored in `backend/data/issues.json`, so you can develop with no database at all.

**2. Frontend**

```bash
cd frontend
npm install
npm start
```

Open http://localhost:8080. The frontend picks the API by itself: on localhost it talks to port 3000, on Vercel it talks to the live API. The only config file is `frontend/js/config.js`, and it holds no secrets.

**3. Environment variables** (all in `backend/.env`)

| Variable | Purpose | Default |
|---|---|---|
| `PORT` | Local API port | `3000` |
| `NODE_ENV` | `development` or `production` | `development` |
| `DATABASE_URL` | Neon connection string. Leave empty to use the local JSON file | empty |
| `DYNAMODB_TABLE` | DynamoDB table name. When set, it wins over `DATABASE_URL` | empty |
| `CORS_ORIGINS` | Allowed browser origins, comma-separated | `http://localhost:8080` |

**4. Postgres (optional, for a real database locally or on Vercel)**

Create a free project at [neon.tech](https://neon.tech), then create the table:

```sql
CREATE TABLE issues (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  title text NOT NULL,
  description text NOT NULL,
  priority text NOT NULL,
  status text NOT NULL DEFAULT 'Open',
  created_at timestamptz NOT NULL DEFAULT now()
);
```

Paste the pooled connection string into `DATABASE_URL` and restart. That is the whole migration: the service layer picks the storage from the environment, no code changes.

## Serverless AWS deployment

The same Express app runs on AWS Lambda unchanged: `backend/lambda.js` wraps it with serverless-http, so API Gateway events become normal Express requests. `infra/` holds the deployment scripts (API Gateway, DynamoDB table, S3 static hosting, IAM policies with least privilege), including a path that runs the whole thing locally against the Floci AWS emulator (`infra/floci/docker-compose.yml`) before touching a real account. The step-by-step record with every command and setting is in [docs/lab-07-deployment.md](docs/lab-07-deployment.md).

## Load testing and security

The scale and security work is written up with real numbers in [docs/lab-08-results.md](docs/lab-08-results.md): a k6 load test comparing one container against three behind a load balancer (p95 latency and requests per second for both runs), rate limiting that returns 429 past the limit, and an audit trail that records every write and every rate-limit rejection. The short version: on one laptop, three workers barely beat one because they share the same CPU, and the data shows it.

## Repository layout

```
backend/    Express API: routes, controllers, storage services, Lambda entry
frontend/   Static site: index.html, css, js (config.js picks the API)
docs/       API contract, AWS deployment record, load test results
infra/      Deployment scripts, IAM policies, Floci docker-compose

```

<img width="1280" height="720" alt="Cloud Issue Tracker screenshot" src="https://github.com/user-attachments/assets/fd223fcc-36fd-4a19-8837-26ad4fc7a08d" />


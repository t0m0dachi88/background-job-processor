# Background Import Service (Vercel + Cloudinary)

An asynchronous **CSV Import Background Processing Service** built with Node.js (ES Modules) and Express, architected for:

- **API:** Vercel Functions (Express zero-config)
- **Background Worker:** Vercel Daemons (Dockerized BullMQ worker)
- **File Storage:** Cloudinary (private `raw` assets with signed downloads)
- **Database:** MongoDB Atlas (Mongoose)
- **Queue:** BullMQ + Upstash Redis

---

## Architecture

```text
Client
  │  POST /api/imports (JWT + multipart CSV, max 4 MB)
  ▼
Express API on Vercel Functions (src/app.js)
  ├── Validates CSV in memory (Multer memoryStorage, no local disk)
  ├── Streams CSV buffer to Cloudinary (resource_type: "raw", type: "private")
  ├── Creates ImportJob { status: "pending", cloudinaryPublicId } in MongoDB Atlas
  ├── Enqueues job (jobId = ImportJob._id) in BullMQ / Upstash Redis
  └── Returns 202 Accepted immediately with { jobId, status: "pending" }

Separate Background Worker on Vercel Daemons (Dockerfile.worker -> src/workers/import.worker.js)
  ├── Pulls jobs from BullMQ / Upstash Redis ("csv-import" queue)
  ├── Transitions ImportJob: pending → processing
  ├── Generates short-lived signed Cloudinary private_download_url & streams CSV
  ├── Streams batches through csv-parse, validates rows
  ├── Idempotently upserts valid rows into ImportedRecord ({ importJob, email } unique index)
  ├── Updates ImportJob progress from MongoDB ground truth after each batch
  └── Marks ImportJob completed & deletes Cloudinary asset (or marks failed & retains asset for retry)
```

---

## Folder Structure

```text
background-import-service/
├── src/
│   ├── config/
│   │   ├── cloudinary.js          # Private raw upload, signed download stream & asset delete
│   │   ├── db.js                  # Reusable MongoDB Atlas connection (serverless-safe)
│   │   └── redis.js               # Upstash-ready IORedis (TLS for rediss://, maxRetriesPerRequest: null)
│   ├── models/
│   │   ├── User.js                # User schema (bcrypt hashing, unique email index)
│   │   ├── ImportJob.js           # Job status, counts, Cloudinary metadata, timestamps
│   │   └── ImportedRecord.js      # Imported rows + { importJob: 1, email: 1 } unique index
│   ├── middleware/
│   │   └── auth.js                # JWT Bearer authentication middleware
│   ├── routes/
│   │   ├── auth.routes.js         # /api/auth/*
│   │   └── import.routes.js       # /api/imports/* + Multer memoryStorage (4 MB limit)
│   ├── controllers/
│   │   ├── auth.controller.js     # Thin auth handlers
│   │   └── import.controller.js   # Thin import handlers
│   ├── services/
│   │   └── import.service.js      # CSV validation, Cloudinary upload/cleanup, history, status
│   ├── queues/
│   │   └── import.queue.js        # BullMQ "csv-import" queue (3 attempts, 2s exponential backoff)
│   ├── workers/
│   │   └── import.worker.js       # Standalone BullMQ worker + graceful SIGTERM handler
│   ├── utils/
│   │   └── csv.js                 # Streaming CSV batch parser (csv-parse)
│   ├── app.js                     # Express app exported for Vercel Functions (no app.listen)
│   └── server.js                  # Local development HTTP server entrypoint
├── test/
│   ├── fixtures/                  # Small CSV fixtures
│   ├── helpers/
│   │   └── mockCloudinary.js      # In-memory Cloudinary stub for fast offline tests
│   ├── auth.test.js               # Auth & JWT tests
│   ├── cloudinary.test.js         # Cloudinary SDK signed URL, stream & vercel.json tests
│   ├── import.test.js             # Upload, Cloudinary error/cleanup, isolation & pagination tests
│   ├── worker.test.js             # Streaming worker & separate-process SIGTERM tests
│   └── reliability.test.js        # Idempotency, retries & crash-recovery tests
├── Dockerfile.worker              # Container image built by Vercel Daemons (Linux amd64)
├── docker-compose.yml             # Local Docker testing for the worker + Redis (+ optional Mongo)
├── vercel.json                    # Vercel Express + Daemons configuration
├── .dockerignore
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

---

## Required Environment Variables

Copy `.env.example` to `.env` for local development (never commit `.env`):

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `MONGO_URI` | **Yes** | — | MongoDB Atlas connection string (`mongodb+srv://...`; `MONGODB_URI` is also accepted as a fallback) |
| `REDIS_URL` | **Yes** | — | Upstash Redis URL (`rediss://default:<password>@<host>:6379`) or local `redis://127.0.0.1:6379` |
| `JWT_SECRET` | **Yes** | — | Long random secret used to sign and verify JWTs |
| `JWT_EXPIRES_IN` | No | `1d` | JWT expiration time (e.g., `1h`, `1d`, `7d`) |
| `CLOUDINARY_CLOUD_NAME` | **Yes** | — | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | **Yes** | — | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | **Yes** | — | Cloudinary API secret |
| `CLOUDINARY_FOLDER` | No | `csv-imports` | Cloudinary folder prefix for uploaded CSVs |
| `MAX_FILE_SIZE_MB` | No | `4` | Upload limit in MB (4 MB stays safely below Vercel Functions' 4.5 MB request body limit) |
| `IMPORT_BATCH_SIZE` | No | `100` | Rows processed per MongoDB `bulkWrite` batch |
| `PORT` | No | `3000` | Local HTTP server port (ignored on Vercel) |

---

## External Service Setup

### 1. MongoDB Atlas Setup

1. Create a free **M0** cluster in [MongoDB Atlas](https://www.mongodb.com/atlas).
2. Under **Database Access**, create a database user with `readWrite` permission on your database.
3. Under **Network Access**, allow access from Vercel serverless/daemon egress IPs (`0.0.0.0/0` for Hobby/dynamic IPs, secured by strong credentials and TLS).
4. Copy the Node.js driver connection string (`mongodb+srv://<user>:<password>@<cluster>.mongodb.net/<db>?retryWrites=true&w=majority`) into `MONGO_URI`.

### 2. Upstash Redis Setup

1. Create a Redis database in [Upstash](https://upstash.com/) in the same region as your Vercel deployment (e.g., `us-east-1` to match Vercel `iad1`).
2. Copy the **TLS Redis URL** (`rediss://default:<password>@<endpoint>.upstash.io:6379`) into `REDIS_URL`.
3. `src/config/redis.js` automatically enables TLS when `REDIS_URL` starts with `rediss://` and sets `maxRetriesPerRequest: null` as required by BullMQ.

### 3. Cloudinary Setup

1. Create a free account in [Cloudinary](https://cloudinary.com/).
2. From the **Programmable Media → Dashboard**, copy `Cloud Name`, `API Key`, and `API Secret` into `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, and `CLOUDINARY_API_SECRET`.
3. How CSVs are protected:
   - Uploads use `resource_type: "raw"` and `type: "private"`, so CSV files are **not publicly accessible** via unsigned URLs.
   - The worker downloads files using `cloudinary.utils.private_download_url(...)` with a short-lived `expires_at` signature (300s) and streams the HTTP response body directly into `csv-parse`.
   - Assets are deleted via `cloudinary.uploader.destroy(publicId, { resource_type: "raw", type: "private", invalidate: true })` only after a job reaches `completed` (or immediately if DB creation / BullMQ enqueueing fails).

---

## Local Setup & Testing the Worker with Docker

Because **Vercel Daemons do not run in `vercel dev`** during the beta, run the API locally with Node and test the worker either directly (`npm run worker`) or inside its real Docker container (`docker compose`).

### 1. Install & Configure

```bash
npm install
cp .env.example .env
# Fill in MONGO_URI, REDIS_URL, JWT_SECRET, and CLOUDINARY_* in .env
```

### 2. Run API and Worker Locally (Two Terminals)

```bash
# Terminal 1 — Express API
npm run dev

# Terminal 2 — Background Worker
npm run worker
```

### 3. Test the Exact Vercel Daemon Docker Image Locally

With Redis in Docker (connecting to your MongoDB Atlas & Cloudinary from `.env`):

```bash
npm run docker:worker
docker compose logs -f worker
```

Or with an isolated local MongoDB container too:

```bash
docker compose --profile local-mongo up --build -d --wait
```

Stop local Docker containers:

```bash
npm run docker:down
```

### 4. Run Automated Tests

The test suite uses an in-memory Cloudinary stub for fast, deterministic execution plus real MongoDB and Redis:

```bash
TEST_MONGODB_URI=mongodb://127.0.0.1:27017/bg_import_test \
TEST_REDIS_URL=redis://127.0.0.1:6379/1 \
JWT_SECRET=test-secret \
npm test
```

*(36 tests across 5 suites covering authentication, Cloudinary SDK signed URLs & streams, uploads/failures/cleanup, streaming worker processing, separate-process `SIGTERM` shutdown, idempotency, retries, and crash recovery.)*

---

## Deployment on Vercel (API Function + Background Daemon)

- **Live Production API URL:** https://background-job-processor.vercel.app
- **Health Check:** https://background-job-processor.vercel.app/health

Both the Express API (Vercel Function) and the BullMQ Worker (Vercel Daemon) deploy together from this single repository via `vercel.json`:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "framework": "express",
  "daemons": {
    "csv-import-worker": {
      "root": ".",
      "entrypoint": "Dockerfile.worker",
      "instances": { "iad1": 1 },
      "resources": { "requests": { "memory": "1Gi" } },
      "terminationGracePeriodSeconds": 60
    }
  }
}
```

### Step-by-Step Deployment

1. Push `background-import-service` as its **own repository** to GitHub (verify `.env` is not committed). *Note: Vercel Daemons (Public Beta) do not yet support projects whose Vercel Root Directory is a subfolder, so keep this project at the repo root.*
2. In the [Vercel Dashboard](https://vercel.com/), import the repository (or run `vercel` from the project directory).
   - Vercel automatically detects Express via `vercel.json` (`"framework": "express"`) and `src/app.js` (`export default app`) without calling `app.listen()`.
   - Vercel builds `Dockerfile.worker` for `linux/amd64` and deploys 1 instance of `csv-import-worker` in `iad1` on **Production** deployments.
3. Add all required **Production Environment Variables** in **Project Settings → Environment Variables**:
   - `MONGO_URI`
   - `REDIS_URL`
   - `JWT_SECRET`
   - `JWT_EXPIRES_IN` (`1d`)
   - `CLOUDINARY_CLOUD_NAME`
   - `CLOUDINARY_API_KEY`
   - `CLOUDINARY_API_SECRET`
   - `CLOUDINARY_FOLDER` (`csv-imports`)
   - `MAX_FILE_SIZE_MB` (`4`)
   - `IMPORT_BATCH_SIZE` (`100`)
4. Deploy to **Production** (`vercel --prod` or merge to your production branch). Daemons only run in Production (and custom environments), not in Preview deployments or `vercel dev`.
5. Confirm both the API (`GET https://<your-app>.vercel.app/health`) and the daemon logs in the Vercel Dashboard show `[Worker] Listening on queue "csv-import"`.

---

## Worker Restart, Idempotency & Failure Recovery

Jobs run with **at-least-once delivery** (not exactly-once execution). Correctness is enforced at the database layer:

- **Idempotency:** `ImportedRecord` enforces a MongoDB unique compound index `{ importJob: 1, email: 1 }`. Batches use `bulkWrite` with `updateOne`, `upsert: true`, and `$setOnInsert`, so re-running any batch never creates duplicate records or overwrites previously imported data. In-CSV duplicate emails are explicitly counted in `failedRecords`.
- **Progress Tracking:** After each batch, `processedRecords` is queried from MongoDB (`ImportedRecord.countDocuments({ importJob })`), so retries never inflate counts. `completedAt` is set only on `completed`, and all writes filter on `status: { $ne: 'completed' }`.
- **Retries & Permanent Failures:** BullMQ retries transient failures up to **3 attempts** with **2s exponential backoff** (`2s`, `4s`) and detects stalled jobs (`lockDuration: 30s`, `stalledInterval: 15s`, `maxStalledCount: 2`). Permanent errors (missing required CSV columns, missing `ImportJob`, Cloudinary `404`) throw `UnrecoverableError` to fail immediately on attempt 1.
- **Graceful `SIGTERM` & Restarts (Vercel Daemons):** When Vercel deploys a new version or stops a daemon instance, it sends `SIGTERM` and waits up to `terminationGracePeriodSeconds` (60s). The worker calls `worker.close()` to stop taking new jobs while letting the active job finish, then closes Redis and MongoDB cleanly. If a process is killed mid-job (e.g., `SIGKILL` or OOM), the CSV remains in Cloudinary until `completed`, BullMQ recovers the stalled job, and the next worker instance finishes the remaining rows without duplicates.

---

## Known Free-Tier Limitations

- **Vercel Daemons Hobby Quotas (Important):**
  - **Provisioned Memory:** **420 GB-hours/month** on the Hobby plan (billed for every hour an instance is running, even while idle). A single `1 GiB` (`1024 MiB`) daemon running continuously consumes ~720 GB-hours/month, which exceeds 420 GB-hours/month—**the daemon will stop once the monthly Hobby quota is exhausted** until the next billing cycle or an upgrade.
  - **Active CPU:** **5 Active CPU-hours/month** on Hobby (only counts actual CPU execution time, not idle polling).
  - **Production-only:** Daemons do not run in Preview deployments or `vercel dev`.
  - **No persistent local disk:** Daemons have ephemeral filesystems; all CSV storage uses Cloudinary and all state lives in MongoDB Atlas + Upstash Redis.
- **Vercel Functions Request Body Limit:** Default max body size is **4.5 MB**; this app enforces a **4 MB** upload limit (`MAX_FILE_SIZE_MB=4`) so multipart uploads stay safely within the free limit.
- **Upstash Redis Free Tier:** BullMQ workers periodically poll Redis (stalled-job checks, blocking pops), which consumes Redis commands even when idle. Monitor Upstash daily/monthly command quotas.
- **MongoDB Atlas M0 & Cloudinary Free Tier:** Subject to free-tier storage/bandwidth/connection caps; deleting CSV assets on job completion minimizes Cloudinary storage usage.

---

## API Testing Examples

Replace `<BASE_URL>` with `http://localhost:3000` (local) or `https://<your-project>.vercel.app` (deployed):

```bash
# 1. Health check
curl <BASE_URL>/health

# 2. Register
curl -X POST <BASE_URL>/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Irfan","email":"irfan@example.com","password":"StrongPassword123"}'

# 3. Login (save the returned token)
curl -X POST <BASE_URL>/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"irfan@example.com","password":"StrongPassword123"}'

# 4. Verify protected route requires auth (returns 401)
curl <BASE_URL>/api/imports

# 5. Upload CSV (returns 202 Accepted immediately with jobId)
curl -X POST <BASE_URL>/api/imports \
  -H "Authorization: Bearer <TOKEN>" \
  -F "file=@test/fixtures/valid.csv;type=text/csv"

# 6. Check job status & progress
curl <BASE_URL>/api/imports/<JOB_ID> \
  -H "Authorization: Bearer <TOKEN>"

# 7. List authenticated user's import history
curl "<BASE_URL>/api/imports?page=1&limit=10" \
  -H "Authorization: Bearer <TOKEN>"
```

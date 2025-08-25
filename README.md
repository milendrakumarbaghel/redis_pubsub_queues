## Redis Queue (Backend + Worker)

This repo demonstrates a simple Redis-backed job queue using a Node.js/TypeScript HTTP backend (producer) and a worker (consumer).

- Backend exposes POST /submit and enqueues jobs into a Redis List named "problems" using LPUSH.
- Worker blocks on the queue using BRPOP to process jobs sequentially.

Although the repo name mentions pub-sub, the current implementation uses a Redis List (queue) pattern, not Redis Pub/Sub channels.

## Project layout

- `backend/` – Express server that accepts submissions and enqueues them in Redis
- `worker/` – Worker that consumes jobs from the Redis list and processes them

## How it works (flow)

1) Client POSTs to `POST http://localhost:3000/submit` with JSON: `{ problemId, code, language }`.
2) Backend serializes the payload and LPUSH-es to Redis list `problems`.
3) Worker blocks on `BRPOP problems 0` and, when a job arrives, parses and “processes” it (simulated delay, logs).

## Prerequisites

- Node.js 18+ and npm
- A running Redis server on `localhost:6379`
	- Option A (Docker):
		```bash
		docker run --name redis -p 6379:6379 -d redis:7-alpine
		```
	- Option B (macOS/Homebrew):
		```bash
		brew install redis
		brew services start redis
		```

Note: Both backend and worker call `createClient()` with defaults, which try `redis://127.0.0.1:6379`.

## Run Redis with Docker

Start a Redis container (foreground detached):

```bash
docker run --name redis -p 6379:6379 -d redis:7-alpine
```

Verify Redis is responding:

```bash
docker exec -it redis redis-cli PING
```

Tail container logs:

```bash
docker logs -n 50 -f redis
```

Stop / start the container:

```bash
docker stop redis
docker start redis
```

Remove the container (data is ephemeral unless persisted):

```bash
docker rm -f redis
```

Run with persistence (volume) and append-only file:

```bash
docker run --name redis -p 6379:6379 -v redis-data:/data -d redis:7-alpine redis-server --appendonly yes
```

Run with a password (update app URLs to include it):

```bash
docker run --name redis -p 6379:6379 -d redis:7-alpine redis-server --requirepass yourpassword
```

Client URL example when using a password:

```ts
// backend/src/index.ts and worker/src/index.ts
import { createClient } from "redis";
const client = createClient({ url: "redis://:yourpassword@127.0.0.1:6379" });
await client.connect();
```

## Install dependencies

Run once per package:

```bash
cd backend && npm install
cd ../worker && npm install
```

## Build TypeScript

Build each package to `dist/`:

```bash
cd backend && npx tsc -p tsconfig.json
cd ../worker && npx tsc -p tsconfig.json
```

If you prefer incremental builds in two terminals, you can run `npx tsc -w` in each package.

## Run

Use two terminals (one for the backend, one for the worker):

Terminal 1 – Backend API (port 3000):

```bash
cd backend
npm run build && npm start
```

Terminal 2 – Worker (blocks on the queue):

```bash
cd worker
npm run build && npm start
```

You should see logs like "Connected to Redis" in the backend and "Worker connected to Redis." in the worker.

## Test the queue end-to-end

In a third terminal, enqueue a test submission via the API:

```bash
curl -X POST http://localhost:3000/submit \
	-H 'Content-Type: application/json' \
	-d '{
		"problemId": "42",
		"code": "print(\"Hello, World!\")",
		"language": "python"
	}'
```

Expected behavior:

- The POST returns: `Submission received and stored.`
- The worker logs:
	- "Processing submission for problemId 42..."
	- shows the `code` and `language`
	- after ~1s: "Finished processing submission for problemId 42."

## Troubleshooting

- Connection refused / ECONNREFUSED: Ensure Redis is running and reachable at `localhost:6379`.
- Port 3000 in use: Stop the conflicting process or change the backend port in `backend/src/index.ts`.
- Custom Redis host/port: Update the client initialization in both `backend/src/index.ts` and `worker/src/index.ts`:
	```ts
	import { createClient } from "redis";
	const client = createClient({ url: "redis://<host>:<port>" });
	await client.connect();
	```

## Notes and extensions

- Retries / dead-letter queue: You could on error LPUSH to a `problems:retry` or `problems:dead` list with metadata.
- Concurrency: Run multiple workers; Redis BRPOP will distribute jobs roughly fairly across them.
- Visibility timeouts: For at-least-once with reprocessing on crash, consider RPOPLPUSH/BRPOPLPUSH + a processing set.
- Pub/Sub: If you want real-time notifications in addition to the queue, add a publisher in the backend and a subscriber in interested services via `client.subscribe()`.

## License

ISC

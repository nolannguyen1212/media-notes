# Media Notes

Media Notes turns a video or audio file into a timestamped transcript, a
cited summary, keywords, keypoints, notes, and a summary audio, each linked
to the moment in the recording it came from. Seven independently deployable
services split the work in two: requests that need an immediate answer go
over gRPC behind one GraphQL gateway, and long AI jobs go over Kafka and a
workflow engine, so every step can fail, retry, and bill credit on its own.

## Features

- **Selective processing**: six independently priced steps (`transcribe`,
  `summarize`, `extract_keywords`, `extract_keypoints`, `generate_notes`,
  `generate_audio_summary`). Only the steps you select run and get billed,
  and finished media can be reprocessed.
- **Custom prompts and voice**: save an instruction per LLM step, and pick a
  TTS voice per request.
- **Uploads**: MP4, MOV, MKV, WebM, MP3, WAV, or M4A up to 500 MiB, checked
  against the stored object. Video thumbnails are generated for free.
- **Standalone audio**: paste text, or let the LLM draft a script, then turn
  it into speech.
- **Trash**: deleted media can be restored for 30 days.
- **Credit billing**: each step reserves credit up front, settles on
  success, and releases it on permanent failure. Credits come from
  Polar-backed subscriptions and top-ups.

## Architecture

<img src="docs/diagrams/architecture.svg" alt="Architecture" width="1000">

The browser only talks to `web`, and `web` only talks to `hermes`. There are
two paths through the system:

- **Request path (synchronous)**: `hermes` exposes GraphQL and calls
  `identity`, `billing`, `media`, and `content` over gRPC with a deadline on
  every call.
- **Processing path (asynchronous)**: `media` publishes a processing request
  to Kafka, `conductor` splits it into steps, and `conductor-worker`
  replicas run each step (Whisper, LLM, TTS). Results are saved in
  `content`, and the outcome flows back to `media` and `billing`.

| Service | Responsibility |
| --- | --- |
| **hermes** | Public GraphQL API. Auth, request limits, aggregates responses |
| **identity** | Users, accounts, sessions |
| **billing** | Subscriptions, credit reservation and settlement |
| **media** | Uploads, source-media metadata, processing requests |
| **content** | Transcripts, summaries, keywords, keypoints, notes, summary audio |
| **conductor** | Workflow orchestration: dependencies, joins, retries, timeouts |
| **conductor-worker** | Whisper, LLM, and TTS execution as a Kafka consumer-group pool |

## How it works

- **Upload**: the browser sends the file straight to MinIO with a presigned
  URL, so media bytes never pass through the services.
- **Processing**: only the selected steps run. Transcription goes first
  because every other step reads the transcript.
- **Retry and failure**: Kafka delivery is at-least-once and every command
  carries an idempotency key, so a crashed worker resumes from the last
  completed step. A retriable failure is redispatched up to
  `CONDUCTOR_MAX_STEP_ATTEMPTS` (3 by default). After that the event goes to
  the dead-letter queue, the workflow fails, and `billing` releases the
  reserved credit. Each worker command times out after
  `WORKER_STEP_TIMEOUT_SECONDS` (600s by default).

## Deployment

<img src="docs/diagrams/deploy.svg" alt="Deployment" width="1000">

- **CI**: every push to `master` builds, lints, and tests the web app and
  every Go service. Each service also has its own workflow that pushes an app
  image, plus a migration image for services that own a database, to GHCR
  tagged with the commit SHA and `latest`.
- **Release**: GitOps. The workflow of a changed service opens a pull request
  in the `k8s-deploy` repository that bumps its image tags; merging it is the
  release. ArgoCD's `root` app keeps the k3s cluster in sync with prune and
  self-heal, running `common` (Postgres, Kafka, Redis, MinIO) and
  `media-notes` (the eight components).
- **Rollout**: the five migration Jobs run in sync wave 0, before the
  Deployments roll out in wave 1.
- **Ingress**: Traefik serves `medianotes.app.bbmonster.online` (web) and
  `medianotes.api.bbmonster.online` (hermes and billing's Polar webhook).

## Getting Started

### Installation

Requirements:

- Docker with Docker Compose for infra (Postgres, Kafka, Redis, MinIO).
- Go 1.26.4 or newer for the six Go services.
- Node.js and pnpm 10 for the web app.
- Python 3.11 or newer for `conductor-worker`.

Each service loads its own `.env`, copied from `.env.example` on first run
by its `make <service>:run` target.

### Running Locally

```bash
make infra:up            # Postgres, Kafka, Kafka UI, Redis, MinIO
make identity:migrate && make billing:migrate && make media:migrate \
  && make content:migrate && make conductor:migrate
```

```bash
make identity:run
make billing:run
make media:run
make content:run
make conductor:run
make hermes:run
make web:dev
```

Web: `http://localhost:5173`. hermes GraphQL: `http://localhost:8086/graphql`.

Or bring everything up in containers: `docker compose --profile app up --build`.

### Testing

```bash
make build             # build the web app and every v2 service
make lint              # lint the web app
make typecheck         # type-check the web app
make test              # run web and v2 service tests
make check             # everything CI runs
```

Run `make help` to list every target across the root and per-service
makefiles.

## Learn more

Full request/event flow, failure and retry behavior, and storage
boundaries live in [docs/architecture.md](docs/architecture.md). Design
decisions are in [docs/adr/](docs/adr/). Service scope and schema are in
[docs/services/](docs/services/).

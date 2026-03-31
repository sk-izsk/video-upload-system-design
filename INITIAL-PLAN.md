# 🎬 Video Upload System — Initial Draft (Rough Plan)

> ⚠️ This is my initial rough design draft.
> Flaws were identified during review and addressed
> in the final architecture document.

---

## Table of Contents

- [Initial Estimates](#initial-estimates)
- [High Level Architecture](#high-level-architecture)
- [Upload Flow](#upload-flow)
- [Processing Pipeline](#processing-pipeline)
- [Trade-offs](#trade-offs)

---

## Initial Estimates

| Parameter          | Value              |
| ------------------ | ------------------ |
| DAU                | ~50,000            |
| Upload rate        | ~5% of DAU         |
| Daily uploads      | ~2,500 videos/day  |
| Avg video size     | ~500MB             |
| Max file size      | 5GB                |
| Avg video duration | 2–15 minutes       |
| Upload spikes      | 3–5x during events |

> Scoped to 20K–50K DAU across Canada and Europe.
> 5 developers, 6-month launch timeline.

---

## High Level Architecture

```mermaid
flowchart TD
    Client["🖥️ Client  (Web / Mobile)"]

    subgraph API Layer
        API["Upload API  (Node.js / Express)"]
    end

    subgraph Storage
        S3_RAW["S3 Raw Bucket  (Private)"]
        S3_PROCESSED["S3 Processed Bucket  (CDN-facing)"]
    end

    subgraph Queue
        QUEUE["BullMQ + Redis"]
    end

    subgraph Workers
        WORKER_360["Worker — 360p"]
        WORKER_720["Worker — 720p"]
        WORKER_1080["Worker — 1080p"]
        THUMB["Worker — Thumbnail"]
    end

    subgraph DB
        PG["PostgreSQL"]
    end

    CDN["CloudFront CDN"]
    SSE["SSE Connection  (Status Updates)"]

    Client -->|"1 - Request presigned URL"| API
    API -->|"2 - Generate presigned URL"| S3_RAW
    API -->|"3 - Save metadata, status=pending"| PG
    API -->|"4 - Return presigned URL"| Client
    Client -->|"5 - Upload video directly"| S3_RAW
    Client -->|"6 - Signal upload complete"| API
    API -->|"7 - Update status=processing"| PG
    API -->|"8 - Enqueue job"| QUEUE
    QUEUE -->|"9 - Dispatch job"| WORKER_360
    QUEUE -->|"9 - Dispatch job"| WORKER_720
    QUEUE -->|"9 - Dispatch job"| WORKER_1080
    QUEUE -->|"9 - Dispatch job"| THUMB
    WORKER_360 -->|"10 - Download raw + transcode"| S3_RAW
    WORKER_720 -->|"10 - Download raw + transcode"| S3_RAW
    WORKER_1080 -->|"10 - Download raw + transcode"| S3_RAW
    THUMB -->|"10 - Download raw + extract"| S3_RAW
    WORKER_360 -->|"11 - Upload 360p"| S3_PROCESSED
    WORKER_720 -->|"11 - Upload 720p"| S3_PROCESSED
    WORKER_1080 -->|"11 - Upload 1080p"| S3_PROCESSED
    THUMB -->|"11 - Upload thumbnail"| S3_PROCESSED
    WORKER_360 -->|"12 - Update status"| PG
    WORKER_720 -->|"12 - Update status"| PG
    WORKER_1080 -->|"12 - Update status"| PG
    THUMB -->|"12 - Save thumbnail URL"| PG
    PG -->|"13 - status=ready"| SSE
    SSE -->|"14 - Notify client"| Client
    S3_PROCESSED --> CDN
```

## Upload Flow

The upload sequence is designed to handle video files without
overwhelming our Node.js API servers by using **Presigned URLs**
to upload directly to S3.

### Step-by-Step Execution

**1. Initialization & Security (Steps 1-2)**

- The Client initiates an upload request (`POST /api/videos/upload-init`).
- The API validates the user's JWT and ensures basic file type
  and size checks pass.

**2. Presigned URL Generation (Steps 2-4)**

- The API generates a **single presigned URL** for the entire file.
- A record is inserted into PostgreSQL with `status: 'pending'`.
- The API returns the `videoId` and the presigned URL to the client.

**3. Direct Data Transfer (Step 5)**

- The Client uploads the raw video file directly to the
  `S3 Raw Bucket` using a single HTTP `PUT` request
  against the presigned URL.
- The Node.js API never touches the video binary.

> **Note to self:** Single presigned URL for the whole file
> keeps things simple for now.
> If a mobile user loses connection mid-upload,
> they will have to restart the entire upload from scratch.
> No chunking, no resume support.
> Can revisit multipart uploads later if needed.

**4. Finalization & Handoff (Steps 6-8)**

- Once upload completes, client calls
  `POST /api/videos/upload-complete`.
- API updates PostgreSQL record to `status: 'processing'`.
- API pushes job to BullMQ queue for async processing.
- Returns `{ status: "processing" }` to client.

## Processing Pipeline

The processing pipeline handles the heavy CPU-intensive transcoding
work asynchronously — keeping it completely separate from the
API servers to avoid crashes under load.

### Step-by-Step Execution

**1. Job Orchestration (Step 8)**

- The Node.js API enqueues a `video_processing` job into
  **BullMQ** (backed by Redis).
- BullMQ acts as our buffer during upload spikes.
- API immediately returns to the client without waiting
  for transcoding to complete.

**2. Parallel Worker Dispatch (Step 9)**

- BullMQ dispatches **one separate job per output format**
  to isolated worker containers running on ECS Fargate:
  - **Worker 1** → 360p (H.264)
  - **Worker 2** → 720p (H.264)
  - **Worker 3** → 1080p (H.264)
  - **Worker 4** → Thumbnail (JPEG at 3s mark)
- All 4 workers run in parallel — fast turnaround time.

**3. Each Worker Independently (Step 10)**

- Each worker:
  1. Downloads the raw video from `S3 Raw Bucket`
  2. Runs `ffmpeg` transcoding / thumbnail extraction
  3. Uploads output to `S3 Processed Bucket`
  4. Updates its own status in PostgreSQL

> **Note to self:** Each worker downloads the full raw video
> independently from S3. For a 500MB file with 4 workers
> that is 2GB of S3 transfer per upload.
> At 2,500 uploads/day this could get expensive.
> Worth revisiting — maybe one worker should download
> once and share the file locally?

**4. State Resolution & Notification (Steps 12-14)**

- Once all workers complete, PostgreSQL status
  updates to `ready`.
- The client is notified via an open **SSE connection**
  that was established immediately after upload.
- Server pushes a single event — clean real-time experience.

> **Note to self:** SSE connection is held open for the entire
> transcoding duration. For large files this could be
> 10–30 minutes. Not sure how this behaves on mobile
> networks that drop frequently.
> If connection drops mid-way the client has no way
> to recover without polling.
> Something to think about.

## Trade-offs

Every decision here is a first pass. Some of these
will likely need revisiting before launch.

### 1. Single Presigned URL vs Multipart Upload

- **The Decision:** Using a single presigned URL for the
  entire file upload.
- **Why:** Simpler to implement. Less moving parts.
  Client just does one HTTP PUT and it's done.
- **The Risk:** Large files on slow mobile connections
  have no resume support. If connection drops at 90%,
  user restarts from zero.
- **Deferred:** Multipart chunking can be added later
  if mobile upload reliability becomes a problem.

### 2. Separate Worker Per Resolution vs Single Worker

- **The Decision:** BullMQ dispatches one job per output
  format to isolated worker containers.
- **Why:** Clean separation of concerns. Each worker
  is independent. Easy to scale individual resolutions.
- **The Risk:** Each worker downloads the same raw file
  independently from S3. 4 workers = 4x the S3 transfer
  cost for the same source file.
- **Deferred:** Could optimise by downloading once and
  sharing locally. Not a priority for MVP.

### 3. SSE vs Polling for Status Notifications

- **The Decision:** Client opens SSE connection after
  upload and waits for server push notification.
- **Why:** Real-time feel. No repeated polling requests.
  Clean UX.
- **The Risk:** Transcoding takes 10–30 minutes for large
  files. Holding an open HTTP connection that long is
  fragile — especially on mobile networks that drop
  constantly. If connection drops the client loses
  context entirely.
- **Deferred:** May need to add polling as a fallback
  or replace SSE entirely with stateless polling.

### 4. H.264 Only vs Multi-Codec

- **The Decision:** Transcode all videos to H.264 (AVC) only.
- **Why:** Maximum device compatibility. Faster encoding
  times. Simpler worker logic.
- **The Risk:** Higher CDN bandwidth costs compared to
  VP9 or AV1. Acceptable for MVP scale.
- **Deferred:** Multi-codec output post-launch if CDN
  costs become significant.

### 5. PostgreSQL vs NoSQL

- **The Decision:** PostgreSQL as primary datastore.
- **Why:** Video pipeline is fundamentally a state machine
  (`pending` → `processing` → `ready`). Need ACID
  guarantees to prevent dirty reads between workers
  and the client UI.
- **The Risk:** Slight overhead vs NoSQL for simple
  reads. Acceptable at this scale.
- **Deferred:** No plans to change this.

### 6. BullMQ vs Kafka

- **The Decision:** BullMQ + Redis for job queue.
- **Why:** Much simpler to operate for a 5-person team.
  Native Node.js ecosystem. Built-in retry logic and
  Bull Board UI for monitoring.
- **The Risk:** Not as battle-tested as Kafka at massive
  scale. Fine for 2,500 uploads/day.
- **Deferred:** Kafka migration path available if scale
  demands it post-launch.

> **Overall Note:** Several decisions here favour
> simplicity and speed of delivery over optimal
> efficiency. The three areas I am least confident
> about are the single presigned URL approach,
> the separate-worker-per-resolution pattern,
> and SSE for long-running async jobs.
> These will be the first things I revisit.

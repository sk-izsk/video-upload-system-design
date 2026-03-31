# Video Upload System Design - 3

> **Source Video:** <https://youtu.be/XAZqmLXy4kY?si=Svp2V23HRzw8HXlL>

---

## Estimates

| Parameter | Value | Calculation |
|-----------|-------|-------------|
| DAU | 2 Billion | — |
| Upload rate | 0.5% daily | — |
| Avg video size | 100MB | At 1080p, H.264 compression |
| Daily uploads | 10M videos/day | 2B × 0.005 |
| Daily storage (raw) | 1 PB/day | 10M × 100MB = 1000 TB |
| Annual storage | 365 PB/year | 1 PB/day × 365 |
| Total storage (10 years) | ~3.65 EB | 365 PB × 10 |
| Actual storage (with copies) | 3–4x higher | Multiple replicas |

### Streaming Bandwidth Estimates

| Parameter | Value | Calculation |
|-----------|-------|-------------|
| Avg videos streamed/user/day | 5 videos | — |
| Avg video duration | 5 minutes | — |
| Streaming bitrate (1080p) | 5 Mbps | — |
| Avg data streamed/user/day | ~0.92 GB | 5 × 5min × 60s × 5Mbps ÷ 8 ÷ 1024 |
| Total daily bandwidth | ~1.83 EB/day | 2B users × 0.9155 GB |

---

## Data Model

### users

| Column | Type |
|--------|------|
| id | integer (PK) |
| username | varchar |
| email | varchar |
| created_at | timestamp |

### videos

| Column | Type |
|--------|------|
| id | integer (PK) |
| title | varchar |
| description | text |
| uploader_id | integer (FK → users) |
| status | varchar |
| views | integer |
| likes_count | integer |
| dislikes_count | integer |
| created_at | timestamp |

### video_metadata

| Column | Type |
|--------|------|
| id | integer (PK) |
| video_id | integer (FK → videos) |
| duration | integer |
| resolution | varchar |
| format | varchar |
| size | integer |
| created_at | timestamp |

### thumbnails

| Column | Type |
|--------|------|
| id | integer (PK) |
| video_id | integer (FK → videos) |
| url | varchar |
| resolution | varchar |
| created_at | timestamp |

### comments

| Column | Type |
|--------|------|
| id | integer (PK) |
| video_id | integer (FK → videos) |
| user_id | integer (FK → users) |
| content | text |
| created_at | timestamp |

### video_reactions

| Column | Type |
|--------|------|
| id | integer (PK) |
| video_id | integer (FK → videos) |
| user_id | integer (FK → users) |
| reaction_type | varchar |
| created_at | timestamp |

### job_tracker

| Column | Type |
|--------|------|
| job_id | varchar (PK) |
| video_id | integer (FK → videos) |
| status | varchar |
| error_message | text |
| metadata | jsonb |
| created_at | timestamp |
| updated_at | timestamp |

### notifications

| Column | Type |
|--------|------|
| id | integer (PK) |
| user_id | integer (FK → users) |
| title | varchar |
| message | text |
| is_read | boolean |
| created_at | timestamp |

---

## API Design (REST API)

Four main endpoints:

### 1. Initiate Upload Session

**`POST /api/videos/upload/initiate`**

- Allows user to initiate an upload session
- **Params:**
  - Video metadata: `title`, `description`, `tags`
  - Number of chunks and their sizes
  - Pre-signed URLs for each chunk

---

### 2. Complete Upload

**`POST /api/videos/upload/complete`**

- Allows user to signal an upload has been completed
- **Params:**
  - `uploadId`

---

### 3. Search Videos

**`GET /api/videos/search?query={query}`**

- Allows user to search for videos
- **Response:**
  - List of video metadata
  - Titles, thumbnails, video IDs

---

### 4. Playback

**`GET /api/videos/{video_id}/playback`**

- Allows user to start playing a video
- **Params:**
  - `video_id`

---

## Step 1 — Upload Flow

- User uploads from client app or browser
  - Authentication is assumed to be done
  - **Rate limiting** applied to prevent spam uploads

- **Video Upload Service** generates pre-signed URLs
  scoped to the relevant chunks
  - User directly uploads video in **smaller chunks**
    via pre-signed URLs to **AWS S3**
  - API servers are never involved in the data transfer
  - Pre-signed URLs are **secure, stable, and efficient**
  - Chunks uploaded **concurrently** via `HTTP PUT`
  - Client tracks progress of each chunk
    and displays feedback in the UI
  - On failure: browser **retries automatically**
  - After certain retries if still failing → **shows error**

- Chunks stored as **part objects** associated
  with the `uploadId` and raw video storage
  - Optional: verify **data integrity** per chunk
    using ETags as checksum

- Once all chunks uploaded, client sends
  `POST /api/videos/upload/complete`

- **API Gateway** validates all chunks received
  then signals storage service to **assemble chunks**
  into final video file in designated bucket
  - Achieved using S3's `CompleteMultipartUpload` API

### Job Tracker Queue

- Upon successful assembly, Video Upload Service
  places a message on the **Job Tracker Queue**
  - Can be implemented using **AWS SQS** or **Kafka**
  - Message includes: metadata, storage location
  - Queue **decouples services** → allows scalability

- **Job Tracker Service** pulls messages off the queue
  - Creates a job in the **Job Database**
  - Stores state relating to processing of that video
  - Upon success/error → user notified accordingly
  - Job data is **write-heavy** →
    **NoSQL (DynamoDB)** makes sense here

- Job Tracker Service then places a message
  on the **Encoding Queue**
  - Can be implemented using **AWS SQS** or **Kafka**

### Encoding Workers

- Encoding Workers pull messages from Encoding Queue
  and start encoding:
  - Compresses video from raw video storage
  - Stores output in encoded video storage bucket
  - Converts into **multiple resolutions**
    and **multiple formats** (MP4, WEBM)
  - High quality compression reduces file size
    without losing quality
  - Results in faster streaming and lower storage costs
  - Uses codecs like **H.264** or **H.265**

- Once encoding complete → worker places message
  in **Media Processing Queue**
  - Critical decoupling step
  - All downstream services rely on video being
    in the correct format
  - Encoding must run **sequentially** before
    media processing begins
  - Media processing tasks run **in parallel**
    and don't depend on each other

### Media Processing Workers (All run in parallel)

**Validation Workers**

- Check content policy using **AI and ML models**

**Thumbnail Workers**

- Generate thumbnails and previews
- Select best frames from the video
- Store in **AWS S3** thumbnail storage bucket
- Replicated to **CDN** across multiple locations
  based on demand / viral status

**Metadata Workers**

- Store variety of video metadata
- Use **PostgreSQL** for structured metadata storage
- Index into **Elastic Search Cluster**
  for fast video search

### Job Update Flow

- Once workers complete their tasks, they send a message
  to the **Job Update Queue**

- **Retry Strategy:**
  - If a worker fails for any reason → retries with
    **exponential backoff**
  - If failure persists past a certain retry limit →
    places a **failure message** in the Job Update Queue

- **Job Tracker Queue** pulls the message and updates
  the corresponding job in the **Job Database** accordingly

- When **ALL jobs are done** (encoding + validation +
  thumbnail + metadata):
  - A **success/error message** is placed in the
    **Notification Queue**
  - This notifies the user that their video processing
    is complete

---

## Step 2 — Received Notification Flow

- When a user logs into the app and uses a feature
  that needs **real-time updates**:
  - The client can establish either:
    - **SSE (Server-Sent Events)** — recommended
    - **WebSocket** — alternative

### Why SSE?

- **SSE is efficient here because:**
  - Lightweight protocol
  - One-directional communication (server → client only)
  - Perfect for push notifications without needing
    bidirectional communication

### SSE Connection Flow

1. SSE connection is established between client and server
2. Connection is forwarded to a selected **stateful server**
3. Server updates a **mapping table** to track:
   - Which users are connected
   - Which server they are connected to
4. Connection is kept alive by sending **heartbeat events**
   to prevent timeouts

---

## Step 3 — Streaming Video

- User clicks on a video
  → Client sends `GET` request using the `video_id`

### Manifest Generation

- The **Streaming Service** constructs a **playback manifest**
  that includes:
  - All possible resolution information
  - Different bitrates available
  - Uses **HLS (HTTP Live Streaming)** format
  - Lists segment URLs for each resolution/bitrate combo

- The manifest URL is returned to the client
  - Client begins fetching video segments based on
    the manifest file
  - Requests are made to the **CDN** to get the
    desired segment

### Adaptive Bitrate Streaming (ABR)

- Client uses **adaptive bitrate** streaming:
  - Continuously monitors the user's network conditions
  - Automatically adjusts bitrate based on available bandwidth:
    - **Good network** → fetches higher resolution segments
    - **Poor network** → switches to lower resolution
  - Goal: Video stays playable and never buffers

### CDN Caching Strategy

| Scenario | Behaviour |
|----------|-----------|
| Segment already cached in nearby CDN | Immediately served to user with **lower latency** |
| Segment not cached | Requested from **S3 Bucket** → then cached at CDN edge for future requests |
| Popular / viral video | Proactively replicated to **multiple CDN locations** based on demand |

---

---

## Architecture Components Summary

### Client Side

| Component | Purpose |
|-----------|---------|
| Client App | Web or mobile application for users |
| CDN | Edge caching for low-latency video delivery |

### API / Gateway Layer

| Component | Purpose |
|-----------|---------|
| Gateway | Rate limiting, authentication, request routing |
| Video Upload Service | Generates presigned URLs, coordinates upload |
| Streaming Service | Generates HLS manifests for playback |
| Search Service | Handles video search queries |
| Stateful Servers | Maintains SSE/WebSocket connections |
| Mapping Table | Tracks user-to-server connections |

### Storage Layer

| Component | Purpose |
|-----------|---------|
| Raw Video Storage (S3) | Stores original uploaded video files |
| Encoded Video Storage (S3) | Stores transcoded video files |
| Thumbnail Storage (S3) | Stores generated thumbnails |
| Job Database (DynamoDB) | Tracks processing job state (write-heavy) |
| Metadata Database (PostgreSQL) | Stores structured video metadata |
| Notification Database | Stores user notifications |
| Elastic Search Cluster | Enables fast video search |

### Queue Layer

| Component | Purpose |
|-----------|---------|
| Job Tracker Queue | Decouples upload from job tracking |
| Encoding Queue | Decouples job tracking from encoding |
| Media Processing Queue | Decouples encoding from validation/thumbnail/metadata |
| Job Update Queue | Collects worker completion/failure messages |
| Notification Queue | Queues user notifications |

### Worker Layer

| Component | Purpose |
|-----------|---------|
| Job Tracker Service | Creates and tracks processing jobs |
| Encoding Workers | Transcodes video to multiple resolutions/formats |
| Validation Workers | Checks content policy using AI/ML |
| Thumbnail Workers | Generates thumbnails and previews |
| Metadata Workers | Extracts and stores video metadata |
| Notification Service | Sends notifications to users |

---

## Key Design Principles

1. **Decoupling via Queues**
   - Every major step is decoupled via message queues
   - Allows independent scaling of each component
   - Provides resilience — if one service fails, others continue

2. **Parallel Processing**
   - Validation, thumbnail, and metadata workers run in parallel
   - Reduces total processing time significantly

3. **Eventual Consistency**
   - Job status updates are eventually consistent
   - Acceptable trade-off for scalability and resilience

4. **CDN-First Delivery**
   - All video segments served via CDN when possible
   - Minimizes latency for end users globally

5. **Retry with Exponential Backoff**
   - All worker failures retry with exponential backoff
   - Prevents cascading failures during temporary issues

6. **Stateless Workers**
   - All workers are stateless and can be scaled horizontally
   - State is stored in databases, not in worker memory

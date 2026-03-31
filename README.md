# 🎬 Video Upload System Design

> System design for a scalable video upload pipeline.
> Covers uploading, processing, and storing videos ready for future playback.
> Designed for a team of 5 developers, 6-month launch timeline,
> and 20,000–50,000 Daily Active Users across Canada and Europe.

---

## Table of Contents

- [Assumptions & Estimates](#assumptions--estimates)
- [System Architecture Diagram](#system-architecture-diagram)
- [Upload Flow](#upload-flow)
- [Processing Pipeline](#processing-pipeline)
- [Technology Stack](#technology-stack)
- [Data Model](#data-model)
- [API Specification](#api-specification)
- [Design Trade-offs](#design-trade-offs)
- [Infrastructure & Deployment](#infrastructure--deployment)
- [Code Snippets](#code-snippets)

---

## Assumptions & Estimates

| Parameter               | Value             | Reasoning                      |
| ----------------------- | ----------------- | ------------------------------ |
| DAU                     | 50,000 (peak)     | Upper bound of given range     |
| Upload rate             | ~5% of DAU        | Conservative estimate          |
| Daily uploads           | ~2,500 videos/day | 50,000 \* 0.05                 |
| Avg video size          | 500MB             | Mix of mobile + desktop        |
| Daily raw storage       | ~1.25 TB/day      | 2,500 \* 500MB                 |
| Daily processed storage | ~2.5 TB/day       | ~2x after 3 resolutions        |
| Max file size           | 5GB               | Covers long desktop recordings |
| Avg video duration      | 2–15 minutes      | Typical user content           |
| Upload spike multiplier | 3–5x              | Events, viral trends           |
| Max uploads per user    | 5 per hour        | Rate limiting threshold        |

> **Note:** These estimates are intentionally scoped to the assignment's
> business context (20K–50K DAU, Canada + Europe).
> Pragmatic choices are made to suit a 5-person team
> and 6-month launch timeline.

---

## System Architecture Diagram

```mermaid
flowchart TD
    Client["🖥️ Client
    (Web / Mobile)"]

    subgraph API Layer
        GW["API Gateway (Rate Limiting + Auth)"]
        API["Upload API Service (Node.js / Express)"]
    end

    subgraph Storage
        S3_RAW["S3 Raw Bucket (Private) raw videos"]
        S3_PROCESSED["S3 Processed Bucket (CDN-facing) transcoded videos + thumbnails"]
    end

    subgraph Queue Layer
        QUEUE["BullMQ + Redis (Job Queue)"]
    end

    subgraph Processing Pipeline
    WORKER["Transcoding Worker (Downloads raw once) Spawns parallel ffmpeg threads: 360p · 720p · 1080p · Thumbnail"]
    end

    subgraph Database Layer
        PG["PostgreSQL (Video Metadata + Status Tracking)"]
        REDIS["Redis (Status Cache + Rate Limiting)"]
    end

    subgraph Notification
        SSE["SSE / Polling (Status Updates)"]
    end

    CDN["☁️ CloudFront CDN (Canada + Europe edges)"]

    Client -->|"1 - POST /api/v1/videos/upload-init"| GW
    GW -->|"2 - Authenticated + rate checked"| API
    API -->|"3 - Generate multipart presigned URLs"| S3_RAW
    API -->|"4 - Save metadata, status=pending"| PG
    API -->|"5 - Return presigned URLs + videoId"| Client
    Client -->|"6 - Upload chunks directly via HTTP PUT"| S3_RAW
    Client -->|"7 - Signal upload complete"| API
    API -->|"8 - CompleteMultipartUpload"| S3_RAW
    API -->|"9 - Update status=processing"| PG
    API -->|"10 - Enqueue transcoding job"| QUEUE
    QUEUE -->|"11 - Dispatch transcoding job"| WORKER
    WORKER -->|"12 - Download raw video ONCE"| S3_RAW
    WORKER -->|"13 - Upload 360p, 720p, 1080p, thumbnail"| S3_PROCESSED
    WORKER -->|"14 - Update status=ready + save asset URLs"| PG
    PG -->|"15 - status=ready"| SSE
    SSE -->|"16 - Notify client"| Client
    S3_PROCESSED -->|"Serve via CDN"| CDN
```

## Upload Flow

The upload sequence is specifically engineered to handle massive video files (up to 5GB) without overwhelming our Node.js API servers. By utilizing **S3 Multipart Uploads** via **Presigned URLs**, we enforce a strict separation between the Control Plane (API) and the Data Plane (S3 Storage).

### Step-by-Step Execution

**1. Initialization & Security (Steps 1-2)**

- The Client initiates an upload request (`POST /api/v1/videos/upload-init`).
- The API Gateway intercepts the request to validate the user's JWT (Authentication) and ensure they haven't exceeded their upload limit of 5 videos per hour (Rate Limiting).

**2. Presigned URL Generation (Steps 3-5)**

- The API requests a Multipart Upload ID from AWS S3. It then generates multiple time-bound Presigned URLs (e.g., one URL for every 5MB chunk of the 500MB video).
- A record is inserted into the PostgreSQL database with `status: 'pending'` to track the upload state.
- The API returns the `videoId`, the S3 `uploadId`, and the array of Presigned URLs back to the Client.

**3. Direct Data Transfer [The Data Plane] (Step 6)**

- The Client uploads the raw video bytes directly to the `S3 Raw Bucket` using HTTP `PUT` requests against the Presigned URLs.
- _Benefit:_ The Node.js API never touches the video binary. Furthermore, because it is a multipart upload, the client can upload chunks in parallel to saturate their bandwidth, and if a mobile user loses connection, they only need to retry the failed 5MB chunk, not the entire 500MB file.

**Resumability & Crash Recovery**
If a client crashes mid-upload, on restart it calls
`GET /api/v1/videos/{videoId}/upload-status`.
The API calls S3's `ListParts` using the stored `s3_upload_id`
to retrieve all successfully uploaded parts.
The client skips those parts and resumes uploading only the
remaining chunks — reusing the same `uploadId`.
No data is lost and no bytes are re-uploaded unnecessarily.

**4. Finalization & Handoff (Steps 7-10)**

- Once the Client successfully uploads all chunks, it sends a finalization signal (`POST /api/v1/videos/upload-complete`) to the API.
- The API calls S3's `CompleteMultipartUpload` command, which stitches the scattered chunks into a single raw video file.
- The API updates the PostgreSQL database record to `status: 'processing'`.
- Finally, the API pushes an event to the BullMQ (Redis) job queue, officially handing the video off to the Asynchronous Processing Pipeline.

> **Note:** Attempting to pipe a 5GB video file directly through an Express.js server would cause severe memory buffering issues and crash the API under concurrent load. Direct-to-S3 multipart uploading is the mandatory industry standard for reliable, resilient large-file ingestion, especially given our 6-month launch timeline and small DevOps team.

## Processing Pipeline

The processing pipeline is the asynchronous engine of the platform. Video transcoding is highly CPU-intensive; performing this synchronously on the API servers would instantly crash the system. By utilizing a **Job Queue (BullMQ + Redis)** and a **Directed Acyclic Graph (DAG)** execution model, we ensure the system scales gracefully during viral upload spikes.

### Step-by-Step Execution

**1. Job Orchestration (Step 10)**

- The Node.js API enqueues a `video_processing` job into **BullMQ** (backed by Redis).
- BullMQ acts as our buffer. If 10,000 users upload a video simultaneously, the API survives because it simply drops 10,000 messages into Redis and immediately responds to the clients.

**2. Parallel Execution [The DAG Pattern] (Step 11)**

- A **single Worker Node** picks up the job from BullMQ.
- The worker downloads the raw video **once** from the `S3 Raw Bucket`
  to its local `/tmp` disk.
- Instead of dispatching separate workers per resolution
  (which would cause each container to download the same
  raw file independently — multiplying S3 transfer costs by 4x),
  the worker spawns parallel local `ffmpeg` threads via `Promise.all()`
  to simultaneously generate:
  - 1080p (H.264)
  - 720p (H.264)
  - 360p (H.264)
  - A static Thumbnail (JPEG at 3s mark)
- This approach downloads the raw file **once** regardless of how many
  output formats are needed — keeping internal data transfer costs minimal.

**3. Asset Finalization & CDN Handoff (Step 12)**

- As each `ffmpeg` process completes, the worker uploads the transcoded media and the thumbnail directly to the `S3 Processed Bucket`.
- This bucket is strictly read-only for users and is fronted by an **AWS CloudFront CDN** to cache the assets at edge locations across Canada and Europe.

**4. State Resolution & Notification (Steps 13-15)**

- The worker updates the video status to `ready` in PostgreSQL.
- The client uses **stateless HTTP polling** as the primary
  notification strategy — checking
  `GET /api/v1/videos/{videoId}/status` every 10 seconds
  with exponential backoff. This is intentionally preferred
  over SSE because:
  - Transcoding can take 10–30 minutes for large files
  - Mobile networks drop connections frequently
  - A stateless poll request can resume instantly after
    any network interruption without losing context
  - SSE holds an open HTTP connection for the full
    transcoding duration — wasteful and fragile on mobile

> **Note:** Autoscaling is the most critical factor here. We do **not** scale the Worker Nodes based on CPU utilization, because `ffmpeg` will inherently consume 100% of available CPU. Instead, we scale the worker fleet based on **Queue Depth** (the number of pending jobs in BullMQ). We accept _Eventual Consistency_—during massive spikes, videos will sit in the `processing` state longer, but the system will remain stable and online.

## Technology Stack

Given the constraints of a **5-developer team** and a **6-month launch window**, this technology stack strictly prioritizes managed services, operational simplicity, and ecosystem familiarity over bleeding-edge complexity.

### 1. API Layer: Node.js & Express

- **Why:** Node.js operates on an event-driven, non-blocking I/O model. Since our API's primary job is to coordinate network requests (generating S3 URLs, querying the database, pushing to Redis) rather than crunching data, Node.js is the perfect fit.

- **Trade-off:** Node.js is single-threaded and poor at CPU-bound tasks. We mitigate this entirely by offloading all video processing to the isolated Worker Nodes.

### 2. Storage Layer: AWS S3

- **Why:** S3 provides infinite, fully-managed horizontal scaling for binary blobs. It natively supports **Presigned URLs** and **Multipart Uploads**, which are mandatory for bypassing our API servers during massive file ingestion.

- **Future-Proofing:** S3 Lifecycle rules can be easily configured to automatically archive the `S3 Raw Bucket` to deep storage (AWS Glacier) after 7 days, drastically reducing costs.

### 3. Database Layer: PostgreSQL

- **Why:** The core of a video pipeline is a state machine (`pending` -> `processing` -> `ready`). We require strict **ACID compliance** to guarantee state transitions. If a worker finishes a 1080p transcode and updates the status to `ready`, we cannot afford a "dirty read" where the UI still sees `processing`. PostgreSQL handles this flawlessly with row-level locking.

- **Why not NoSQL (MongoDB)?** While NoSQL is great for unstructured read-heavy catalogs, tracking complex job states and relational metadata (Users -> Videos -> Transcoding Jobs) across a distributed system requires the transactional safety of SQL.

### 4. Message Queue: BullMQ + Redis

- **Why:** BullMQ is a robust, Redis-based queue system native to the Node.js ecosystem. For a 5-person team, it is vastly easier to deploy and monitor than a heavy Apache Kafka cluster. It provides out-of-the-box support for job retries, dead-letter queues (for corrupted videos), and concurrency controls.

- **Cache Bonus:** Since we are already provisioning Redis for BullMQ, we can reuse the same cluster to cache popular video metadata and handle API Gateway rate limiting.

### 5. Video Processing: FFmpeg (Dockerized Workers)

- **Why:** FFmpeg is the undisputed industry standard for media manipulation. By wrapping FFmpeg inside Docker containers, we create stateless worker nodes.

- **Codec Choice (H.264):** We strictly output to **H.264 (AVC)**. While newer codecs like VP9 or AV1 save CDN bandwidth, they require exponentially more CPU compute time. H.264 guarantees the fastest queue processing times and 100% device playback compatibility.

### 6. Content Delivery: AWS CloudFront (CDN)

- **Why:** Our target audience is distributed across Canada and Europe. Serving video directly from a centralized S3 bucket in one region (e.g., `us-east-1`) would result in high latency and buffering. CloudFront caches the processed videos at edge locations globally, cutting latency and reducing expensive S3 outbound data transfer costs.

> **Note:** Every technology chosen here requires minimal infrastructure management. A small DevOps team can spin up RDS, Elasticache (Redis), and S3 via Terraform in hours. This frees the 5 developers to focus purely on the business logic, API orchestration, and FFmpeg pipeline rather than managing database shards or Kafka partitions.

## Data Model

To support strict state tracking and guarantee that users and workers are always in sync, the primary datastore is a **PostgreSQL** relational database.

The schema is specifically scoped to the upload and transcoding lifecycle, intentionally omitting out-of-scope features like comments, likes, or viewing analytics.

### Entity-Relationship Diagram (DBML)

```dbml
Enum video_status {
  pending
  uploading
  processing
  ready
  failed
}

Table users {
  id uuid [primary key]
  email varchar
  created_at timestamp
}

Table videos {
  id uuid [primary key]
  uploader_id uuid [ref: > users.id]
  title varchar
  status video_status [default: 'pending']
  s3_raw_key varchar [note: 'Path to original file']
  s3_upload_id varchar [note: 'S3 Multipart Upload ID for resume support']
  total_parts integer [note: 'Total expected chunk count']
  created_at timestamp
  updated_at timestamp

  indexes {
    uploader_id
    status
  }
}

Table video_assets {
  id uuid [primary key]
  video_id uuid [ref: > videos.id]
  asset_type varchar [note: 'e.g., 1080p, 720p, thumbnail']
  s3_processed_key varchar
  file_size bigint
  created_at timestamp
}

Table job_tracker {
  job_id varchar [primary key, note: 'BullMQ Job ID']
  video_id uuid [ref: > videos.id]
  worker_id varchar [note: 'Tracks which node took the job']
  status varchar [note: 'active, completed, failed']
  error_message text [note: 'Captures ffmpeg crash logs']
  started_at timestamp
  completed_at timestamp
}
```

## 🔌 API Specification

👉 [View API Specs](./APISPECS.md)

## ⚖️ Design Trade-offs

Every architectural decision in this system was made by weighing the constraints of a **5-developer team** and a **6-month timeline** against the need to support up to **50,000 DAU** reliably.

### 1. Transcoding Speed vs. CDN Costs (H.264 vs. VP9/AV1)

- **The Decision:** The MVP pipeline will transcode all videos exclusively into **H.264 (AVC)**.

- **The Trade-off:** Newer codecs like VP9 and AV1 offer 30–50% better compression, which would significantly reduce our CloudFront CDN outbound data costs. However, they require exponentially more CPU compute time. Given our limited worker pool and tight launch window, H.264 guarantees the fastest processing queue times, cheaper worker nodes, and 100% device playback compatibility. Multi-codec output is deferred to post-launch optimization.

### 2. System Resilience vs. Real-Time UI (Eventual Consistency)

- **The Decision:** Video processing is strictly asynchronous via BullMQ, relying on **Eventual Consistency**.

- **The Trade-off:** When a user uploads a video, it is not instantly available for viewing. If a viral trend causes a massive upload spike, the queue depth will increase, and users will see a "Processing..." state for several minutes. We trade immediate availability for absolute system resilience—the queue acts as a shock absorber so our worker nodes and database never crash under sudden load.

### 3. Client Complexity vs. Backend Stability (Multipart S3 Ingestion)

- **The Decision:** Implementing S3 Multipart Uploads directly from the client via Presigned URLs.

- **The Trade-off:** This significantly increases the complexity of the frontend codebase. The client application must handle file chunking, parallel HTTP requests, ETag collection, and retry logic for dropped mobile connections. We accept this heavy frontend tax because routing 5GB video files through a Node.js Express server would cause memory exhaustion and catastrophic backend failures.

### 4. ACID Compliance vs. Write Speed (PostgreSQL vs. NoSQL)

- **The Decision:** Using PostgreSQL instead of a NoSQL database like MongoDB.

- **The Trade-off:** NoSQL databases are excellent for fast, unstructured writes (which is why they are often suggested for content catalogs). However, a video pipeline is fundamentally a state machine (`pending` -> `processing` -> `ready`). We traded the horizontal write-scaling of NoSQL for the **ACID guarantees and row-level locking** of PostgreSQL to prevent race conditions and "dirty reads" between the worker nodes and the client UI.

> **Note:** A common trap in system design is attempting to build a "YouTube scale" microservices mesh for a platform with 50k DAU. By accepting eventual consistency and offloading the heaviest lifting (storage and edge delivery) to managed AWS services, a small team of 5 developers can comfortably build, deploy, and maintain this system within 6 months.

## Infrastructure & Deployment

With a **5-developer team** and a strict **6-month launch timeline**, adopting a massive Kubernetes (EKS) cluster would introduce crippling DevOps overhead. Therefore, the infrastructure strategy relies heavily on **Serverless Containers** and **Managed AWS Services** orchestrated via Infrastructure as Code (IaC).

### 1. Compute Layer: AWS ECS (Fargate)

Instead of managing raw EC2 instances, we deploy both the Node.js API and the FFmpeg Worker Nodes as Docker containers running on **AWS Elastic Container Service (ECS) with Fargate**.

- **API Service:** Runs as a standard ECS web service behind an Application Load Balancer (ALB). Autoscales based on standard CPU/Memory utilization.
- **FFmpeg Workers:** Runs as an ECS background worker service.
- **Autoscaling the Workers:** We configure an AWS Target Tracking
  Scaling Policy tied to the **BullMQ queue depth** (monitored via
  a custom CloudWatch metric). If the queue backs up with unprocessed
  videos, Fargate instantly spins up more FFmpeg containers to chew
  through the backlog, then scales down when the queue is empty
  to save cost.

### 2. Data & Storage Layer

- **PostgreSQL:** Hosted on **AWS RDS (Multi-AZ)**. Automated daily backups, point-in-time recovery, and zero-downtime minor version patching are handled by AWS.

- **Redis:** Hosted on **AWS ElastiCache**. Used for BullMQ job state and API rate limiting.
- **Storage:** **AWS S3** with strict IAM bucket policies. The `Raw` bucket is private. The `Processed` bucket is only accessible via **AWS CloudFront** (CDN) utilizing Origin Access Control (OAC) to prevent users from bypassing the CDN and racking up expensive direct-S3 egress fees.

### 3. CI/CD Pipeline (GitHub Actions)

To keep tooling consolidated, we use GitHub Actions for continuous integration and deployment.

1. **Lint & Test:** On Pull Request to `main`, run Jest unit tests and ESLint.
2. **Build:** On merge to `main`, build the Docker images (`api-server:latest`, `worker-node:latest`).
3. **Push:** Push the images to **AWS ECR** (Elastic Container Registry).
4. **Deploy:** Trigger an ECS service update to seamlessly roll out the new containers with zero downtime.

### 4. Monitoring, Observability, & Alerts

- **Logs & Metrics:** All containers pipe `stdout` logs natively into **AWS CloudWatch**.

- **Critical Alerts (PagerDuty / Slack integration):**
  - **API 5xx Errors:** Alarm if the Node.js API server error rate
    exceeds 1% — indicates a crash or unhandled exception.
  - **BullMQ Failed Jobs:** Alarm if any job lands in the
    BullMQ failed queue after exhausting all 3 retry attempts —
    indicates a corrupted video file or a broken ffmpeg worker.
    Failed jobs are preserved in Redis and visible via Bull Board UI
    for manual inspection.
  - **High Queue Depth:** Alarm if the BullMQ transcoding queue
    exceeds 100 pending jobs — indicates worker nodes are
    under-provisioned or have crashed. This triggers an ECS
    autoscaling event to spin up additional worker containers.
  - **Worker CPU Saturation:** Alarm if worker ECS tasks sustain
    > 90% CPU for more than 5 minutes — ffmpeg is CPU-intensive
    > and sustained saturation may indicate the concurrency limit
    > needs adjusting.

### 5. Infrastructure as Code (IaC)

- **Terraform:** Every AWS resource (VPCs, Subnets, ECS Clusters, RDS databases, S3 buckets, IAM roles) is defined in Terraform (`.tf` files) and stored in the version control repository.

- **Why:** This ensures the infrastructure is reproducible. If we need to spin up a `staging` environment or a completely isolated European cluster to comply with GDPR data residency laws, we can do so in minutes simply by changing variables in the Terraform workspace.

> **Note:** Why not Kubernetes? While K8s is the industry standard for massive microservice architectures, it is an operational nightmare for a small team. AWS ECS on Fargate provides 90% of the benefits of Kubernetes (container orchestration, autoscaling, self-healing) with 10% of the operational burden. This allows our 5 developers to spend their 6 months writing business logic and FFmpeg pipelines, rather than debugging `kube-proxy` networking issues.

## Code Snippets

👉 [View Code snippet](./CODESNIPPET.md)

## Improvements & Future Scope (Phase 2)

If you are interested to see future improvements and scopes
it is available here:

👉 [View Improvements draft](./IMPROVEMENTS.md)

---

## Disclaimer

For disclaimer and credits
it is available here:

👉 [View Disclaimer draft](./DISCLAIMER.md)

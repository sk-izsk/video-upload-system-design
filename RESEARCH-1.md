# Video Uploading System Design - 1

> **Source Video:** https://youtu.be/jWRW2xGMqSw?si=kYMZ6efFS_xVMYh3

---

## Step 1 — Uploading

- Use **pre-signed URL**
  - Provided by backend server to frontend
  - Allows frontend to directly access blob storage (S3)
  - Blob storage also provides **multi-chunk upload** in smaller pieces
  - Suitable for slower connections
  - Clients upload chunks **in parallel**

---

## Step 2 — Video Transcoding

- Users upload in many different formats:
  - iPhone → HEVC
  - Android → H.264
  - Final Cut Pro → Pro Res
- We need to make sure video is playable regardless of device
- So we need **transcoding**
  - Build a processing pipeline that converts one video into
    **multiple resolutions**
  - Multiple resolutions allow playback in native resolution
    without bottlenecking the client system
  - Uses bandwidth in the most efficient way

### Codec Options

| Codec | Bandwidth | Compatibility | Notes |
|-------|-----------|---------------|-------|
| H.264 (AVC) | Higher BW | Works everywhere | Most compatible |
| VP9 | Lower BW | Wide device support | Good balance |
| AV1 | Lowest BW | Limited HW support | CPU intensive encode |

> We need to encode into all of the above for maximum coverage.

---

## Step 2b — Container

- For each upload we end up with **multiple files**
- We package these into a container format:
  - **MP4** — maximum compatibility
  - **WEBM** — web optimization

- Each upload can result in **20–50 files**
- We handle this efficiently using a workflow model called
  **DAG (Directed Acyclic Graph)**

### How DAG Works

- Split the video into segments based on **keyframes**
- Keyframes are standalone — they do not reference other frames
- This allows each segment to be processed **independently**
- The workflow then splits into multiple parallel streams:
  - **Video stream** → inspection, transcoding, thumbnail, watermark
  - **Audio stream** → audio encoding
  - **Metadata stream** → metadata extraction
- Each stream takes its own path through the system

### Parallel Workers

- Video can have **hundreds of workers** running simultaneously
  - One worker handles 1080p transcoding
  - Another handles 720p
  - Another handles 360p
  - And so on
- Audio processing handled in a **separate dedicated worker**
- Thumbnail generation and subtitle extraction in **separate workers**
- **Key point:** all workers run in **parallel** — not sequentially
  - This is the core benefit of the DAG model
- Each task completes and moves to the **next state for assembly**

---

## Step 3 — Streaming

- Modern streaming uses **Adaptive Bitrate Streaming**
- Modern players do **not** download a single file
  - Instead they download **multiple chunks** of the video

### How Adaptive Bitrate Works

- If network bandwidth is high → player chooses **higher resolution**
- If network bandwidth is low → player chooses **lower resolution**
- Goal: video stays playable and never buffers

### Manifest Files

- Handled via a **primary manifest file** (think of it as an index)
  - Primary index contains details of all available formats
  - Each format has its **own manifest file** containing:
    - URLs of each individual segment
- Player reads manifests
- Player monitors **bandwidth of recent segment downloads**
- Player fetches the most appropriate segments automatically

### HTTP Range Requests

- Player makes HTTP range requests
  - Example: bytes `1000–2000` of segment 5 of the 720p version
- If a user skips directly to minute 47:
  - Player calculates exactly which segments to fetch
  - Requests only those segments from transcoded storage

### CDN Distribution

- Segments are stored in **Content Delivery Networks (CDNs)**
  from transcoded storage
- Popular or viral videos are cached in CDNs
  across **multiple geographic locations**
- Users stream from the **nearest CDN edge location**
  - Reduces latency significantly due to geographic proximity
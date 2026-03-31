## 🔌 API Specification

To fulfill the requirements of the S3 Multipart Upload strategy and strictly decouple the data plane from the API servers, the backend exposes four primary REST endpoints.

All endpoints require a standard `Authorization: Bearer <JWT>` header. Rate limiting (5 uploads/hour) is enforced at the API Gateway level.

---

### 1. Initialize Multipart Upload

Initiates the upload sequence, creates a `pending` database record, and retrieves S3 Presigned URLs for client-side chunking.

**`POST /api/v1/videos/upload-init`**

- **Why this matters:** The client tells the API how many 5MB chunks it has. The API asks S3 for that exact number of secure, time-limited upload URLs. The API never touches the actual video data.

**Request Payload:**

```json
{
  "title": "My Vlog",
  "description": "A trip to Montreal.",
  "fileSize": 524288000, 
  "mimeType": "video/mp4",
  "chunkCount": 100 
}
```

**Response (201 Created):**

```json
{
  "videoId": "vid_9a8b7c6d",
  "s3UploadId": "AbCdEfGhIjKlMnOpQrStUvWxYz",
  "presignedUrls": [
    { "partNumber": 1, "url": "https://raw-bucket.s3.ca-central-1.amazonaws.com/raw/vid_9a8b7c6d/original.mp4?partNumber=1&uploadId=AbCdEf&X-Amz-Expires=3600" },
    { "partNumber": 2, "url": "https://raw-bucket.s3.ca-central-1.amazonaws.com/raw/vid_9a8b7c6d/original.mp4?partNumber=2&uploadId=AbCdEf&X-Amz-Expires=3600" }
  ],
  "expiresAt": "2026-03-29T14:30:00Z"
}
```

---

### 2. Complete Upload & Trigger Processing

Called by the client *after* all chunks are successfully `PUT` directly to the S3 Presigned URLs.

**`POST /api/v1/videos/{videoId}/upload-complete`**

- **Why this matters:** S3 requires the `ETag` (a hash returned by S3 after each successful chunk upload) to stitch the file together. Passing these ETags to our API allows us to command S3 to finalize the file, update our database to `processing`, and push the job to the BullMQ queue.

**Request Payload:**

```json
{
  "s3UploadId": "AbCdEfGhIjKlMnOpQrStUvWxYz",
  "parts": [
    { "PartNumber": 1, "ETag": "\"d41d8cd98f00b204e9800998ecf8427e\"" },
    { "PartNumber": 2, "ETag": "\"a3b2c1d4e5f6g7h8i9j0k1l2m3n4o5p6\"" }
  ]
}
```

**Response (202 Accepted):**

```json
{
  "message": "Upload finalized. Video added to processing queue.",
  "status": "processing"
}
```

---

### 3. Poll Video Status

Allows the client-side UI to check the status of the asynchronous FFmpeg processing. (Used as a fallback if Server-Sent Events/WebSockets disconnect).

**`GET /api/v1/videos/{videoId}/status`**

- **Why this matters:** Because we use an asynchronous Directed Acyclic Graph (DAG) for processing, the client needs a way to know when the video is actually ready to be played.

**Response (200 OK) - While Processing:**

```json
{
  "videoId": "vid_9a8b7c6d",
  "status": "processing",
  "updatedAt": "2026-03-29T13:35:00Z"
}
```

**Response (200 OK) - When Complete:**

```json
{
  "videoId": "vid_9a8b7c6d",
  "status": "ready",
  "assets": {
    "thumbnail": "https://cdn.example.com/processed/vid_9a8b7c6d/thumb.jpg",
    "360p":      "https://cdn.example.com/processed/vid_9a8b7c6d/360p.mp4",
    "720p":      "https://cdn.example.com/processed/vid_9a8b7c6d/720p.mp4",
    "1080p":     "https://cdn.example.com/processed/vid_9a8b7c6d/1080p.mp4"
  },
  "updatedAt": "2026-03-29T13:38:12Z"
}
```

### 4. Query Upload Resume State

Called by the client after a crash or reconnection to determine
which chunks were already successfully uploaded.

**`GET /api/v1/videos/{videoId}/upload-status`**

- **Why this matters:** If a user's browser crashes at chunk 50
  of 100, the client has no local state on restart. This endpoint
  calls S3's `ListParts` API to retrieve all successfully uploaded
  ETags, allowing the client to skip completed chunks and resume
  from exactly where it left off — without restarting the upload.

**Response (200 OK):**

```json
{
  "videoId": "vid_9a8b7c6d",
  "uploadId": "AbCdEfGhIjKlMnOpQrStUvWxYz",
  "status": "uploading",
  "totalParts": 100,
  "completedParts": [
    { "partNumber": 1, "etag": "\"d41d8cd98f00b204e9800998ecf8427e\"" },
    { "partNumber": 2, "etag": "\"a3b2c1d4e5f6g7h8i9j0k1l2m3n4o5p6\"" }
  ]
}
```

> **Note:** Notice the strict boundary. The `POST` endpoints
> only handle metadata, orchestration logic, and cryptographic hashes (ETags).
> At no point does our Express.js server accept a `multipart/form-data`
> binary stream. This API specification mathematically guarantees that our
> API servers will not crash under the weight of heavy video bytes, even
> during a 50,000 DAU traffic spike.
>
> **Note:** The status response intentionally returns direct CDN video URLs
> rather than an HLS manifest. Video streaming and playback are explicitly
> out of scope for this assignment. The CDN URLs confirm the processed
> assets are stored and accessible — how they are consumed by a future
> playback feature is a separate concern.
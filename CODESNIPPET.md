## 💻 Code Snippets

To bridge the gap between high-level architecture and actual implementation,
here are simplified core logic snippets for the **Control Plane**
(All API Endpoints) and the **Processing Pipeline** (BullMQ Worker).

---

### 1. Generating S3 Presigned URLs (Node.js / Express)

This endpoint initializes the multipart upload and returns the exact URLs
the client needs to bypass the API and upload directly to S3.

*We use the official `@aws-sdk/client-s3` (v3) to keep the bundle size small.*

```javascript
import {
  S3Client,
  CreateMultipartUploadCommand,
  UploadPartCommand,
  CompleteMultipartUploadCommand,
  ListPartsCommand,
} from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
import express from "express";
import { v4 as uuidv4 } from "uuid";

const s3 = new S3Client({ region: process.env.AWS_REGION });
const router = express.Router();

// ============================================================
// POST /api/v1/videos/upload-init
// Initiates a multipart upload session and returns presigned
// URLs for each chunk — client uploads directly to S3
// ============================================================

router.post("/upload-init", async (req, res) => {
  const { filename, mimeType, chunkCount } = req.body;
  const videoId = `vid_${uuidv4()}`;
  const s3Key = `raw-uploads/${videoId}_${filename}`;

  // 1. Tell S3 to start a multipart upload session
  const command = new CreateMultipartUploadCommand({
    Bucket: process.env.S3_RAW_BUCKET,
    Key: s3Key,
    ContentType: mimeType,
  });
  const { UploadId } = await s3.send(command);

  // 2. Generate a secure presigned URL for every chunk
  const presignedUrls = [];
  for (let i = 1; i <= chunkCount; i++) {
    const partCommand = new UploadPartCommand({
      Bucket: process.env.S3_RAW_BUCKET,
      Key: s3Key,
      UploadId: UploadId,
      PartNumber: i, // Chunks must be numbered sequentially (1, 2, 3...)
    });

    // URL expires in 1 hour
    const url = await getSignedUrl(s3, partCommand, { expiresIn: 3600 });
    presignedUrls.push({ partNumber: i, url });
  }

  // 3. Save pending state to PostgreSQL
  //    Also store s3UploadId + totalParts for crash recovery support
  await db.videos.insert({
    id: videoId,
    status: "pending",
    s3RawKey: s3Key,
    s3UploadId: UploadId,
    totalParts: chunkCount,
  });

  // 4. Return the upload map to the client
  return res.status(201).json({ videoId, uploadId: UploadId, presignedUrls });
});

// ============================================================
// POST /api/v1/videos/:videoId/upload-complete
// Called after all chunks are uploaded to S3.
// Commands S3 to assemble chunks, then enqueues transcoding job.
// ============================================================

router.post("/:videoId/upload-complete", async (req, res) => {
  const { videoId } = req.params;
  const { s3UploadId, parts } = req.body;

  // 1. Retrieve the s3 raw key from DB
  const video = await db.videos.findById(videoId);

  // 2. Command S3 to assemble all chunks into the final video file
  await s3.send(
    new CompleteMultipartUploadCommand({
      Bucket: process.env.S3_RAW_BUCKET,
      Key: video.s3RawKey,
      UploadId: s3UploadId,
      MultipartUpload: {
        Parts: parts.map((p) => ({
          PartNumber: p.PartNumber,
          ETag: p.ETag,
        })),
      },
    })
  );

  // 3. Update DB status to processing
  await db.videos.updateStatus(videoId, "processing");

  // 4. Enqueue transcoding job to BullMQ
  //    API's job is done here — processing is fully async from this point
  await transcodingQueue.add(
    "transcode-video",
    {
      videoId,
      rawS3Key: video.s3RawKey,
    },
    {
      attempts: 3,
      backoff: { type: "exponential", delay: 5000 },
      removeOnComplete: true,
      removeOnFail: false, // keep failed jobs for manual inspection
    }
  );

  return res.status(202).json({
    message: "Upload finalized. Video added to processing queue.",
    status: "processing",
  });
});

// ============================================================
// GET /api/v1/videos/:videoId/status
// Primary polling endpoint — client checks every 10 seconds.
// Redis cache absorbs repeated poll requests off PostgreSQL.
// ============================================================

router.get("/:videoId/status", async (req, res) => {
  const { videoId } = req.params;

  // 1. Check Redis cache first — avoid hammering PostgreSQL
  //    on frequent polls (every 10 seconds per active client)
  const cached = await redis.get(`video:${videoId}:status`);
  if (cached) {
    return res.status(200).json(JSON.parse(cached));
  }

  // 2. Cache miss — query PostgreSQL
  const video = await db.videos.findById(videoId);

  if (!video) {
    return res.status(404).json({ error: "Video not found." });
  }

  // 3. Build response based on current status
  const response =
    video.status === "ready"
      ? {
          videoId,
          status: "ready",
          assets: await db.videoAssets.findByVideoId(videoId),
          updatedAt: video.updatedAt,
        }
      : {
          videoId,
          status: video.status, // pending | processing | failed
          updatedAt: video.updatedAt,
        };

  // 4. Cache result for 10 seconds to absorb polling load
  await redis.set(
    `video:${videoId}:status`,
    JSON.stringify(response),
    "EX",
    10
  );

  return res.status(200).json(response);
});

// ============================================================
// GET /api/v1/videos/:videoId/upload-status
// Crash recovery endpoint — called on client restart.
// Asks S3 which chunks were already uploaded so client
// can resume without re-uploading completed parts.
// ============================================================

router.get("/:videoId/upload-status", async (req, res) => {
  const { videoId } = req.params;

  // 1. Retrieve upload session details from DB
  const video = await db.videos.findById(videoId);

  if (!video || !video.s3UploadId) {
    return res.status(404).json({
      error: "Upload session not found or already completed.",
    });
  }

  // 2. Ask S3 which parts have already been successfully uploaded
  //    This is the key to resumability — S3 tracks all completed parts
  const { Parts } = await s3.send(
    new ListPartsCommand({
      Bucket: process.env.S3_RAW_BUCKET,
      Key: video.s3RawKey,
      UploadId: video.s3UploadId,
    })
  );

  // 3. Return completed parts to client
  //    Client skips these and only uploads the remaining chunks
  return res.status(200).json({
    videoId,
    uploadId: video.s3UploadId,
    status: "uploading",
    totalParts: video.totalParts,
    completedParts: Parts.map((p) => ({
      partNumber: p.PartNumber,
      etag: p.ETag,
    })),
  });
});
```

---

### 2. FFmpeg Transcoding Worker (BullMQ)

This represents the code running on the isolated ECS Worker Nodes.
It listens to the Redis queue, downloads the raw file **once**,
executes all transcoding in parallel, and updates the database.

```javascript
import { Worker } from "bullmq";
import ffmpeg from "fluent-ffmpeg";
import { s3Download, s3Upload } from "./utils/s3Helpers.js";

const RESOLUTIONS = [
  { name: "1080p", size: "1920x1080" },
  { name: "720p",  size: "1280x720"  },
  { name: "360p",  size: "640x360"   },
];

const transcodingWorker = new Worker("video-jobs", async (job) => {
  const { videoId, rawS3Key } = job.data;
  const localRawPath = `/tmp/${videoId}_raw.mp4`;
  const localFiles = [localRawPath];

  try {
    // 1. Update DB state to processing
    await db.videos.updateStatus(videoId, "processing");

    // 2. Download raw video from S3 ONCE
    // Critical: one download regardless of how many output formats.
    // Downloading separately per resolution would multiply S3
    // transfer costs by 4x for the same source file.
    await s3Download(rawS3Key, localRawPath);

    // 3. Transcode all resolutions + thumbnail IN PARALLEL
    // Promise.all spawns concurrent ffmpeg threads on the same
    // local file — no repeated S3 downloads needed.
    const assets = await Promise.all([

      // Transcode each resolution concurrently
      ...RESOLUTIONS.map(async (res) => {
        const localPath = `/tmp/${videoId}_${res.name}.mp4`;
        localFiles.push(localPath);

        await new Promise((resolve, reject) => {
          ffmpeg(localRawPath)
            .output(localPath)
            .videoCodec("libx264")
            .size(res.size)
            .on("end", resolve)
            .on("error", reject)
            .run();
        });

        const s3Key = `processed/${videoId}/${res.name}.mp4`;
        await s3Upload(localPath, s3Key);

        return {
          type: res.name,
          url: `${process.env.CDN_BASE_URL}/${s3Key}`,
        };
      }),

      // Generate thumbnail in parallel (same local raw file)
      (async () => {
        const thumbPath = `/tmp/${videoId}_thumb.jpg`;
        localFiles.push(thumbPath);

        await new Promise((resolve, reject) => {
          ffmpeg(localRawPath)
            .screenshots({
              timestamps: [3], // Extract frame at 3 second mark
              filename: `${videoId}_thumb.jpg`,
              folder: "/tmp",
              size: "1280x720",
            })
            .on("end", resolve)
            .on("error", reject);
        });

        const s3Key = `processed/${videoId}/thumbnail.jpg`;
        await s3Upload(thumbPath, s3Key);

        return {
          type: "thumbnail",
          url: `${process.env.CDN_BASE_URL}/${s3Key}`,
        };
      })(),
    ]);

    // 4. Save all asset URLs to DB + mark video as ready
    await db.videos.updateAssets(videoId, assets);
    await db.videos.updateStatus(videoId, "ready");

  } catch (error) {
    // Log error to job tracker table for debugging
    await db.job_tracker.logError(job.id, error.message);

    // Throwing triggers BullMQ's automatic retry logic
    // (3 attempts with exponential backoff as configured)
    throw error;

  } finally {
    // CRITICAL: Clean up ALL local tmp files after every job
    // A common mistake is leaving large video files in /tmp.
    // Within hours the container disk fills up and the worker
    // crashes silently. This ensures the worker stays stateless.
    cleanLocalFiles(localFiles);
  }
}, {
  connection: redisConnection,
  concurrency: 2, // Process max 2 videos simultaneously per container
                  // ffmpeg is CPU-intensive — more than 2 causes throttling
});
```
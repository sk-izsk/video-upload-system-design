## 🔮 Improvements & Future Scope (Phase 2)

While the current MVP successfully handles resilient uploads and basic transcoding, here are the architectural optimizations planned for the next phase of scale:

### 1. Adaptive Bitrate Streaming (HLS/DASH)

Currently, the pipeline outputs monolithic `.mp4` files for each resolution. To provide a true modern playback experience, the processing pipeline should be upgraded to output **HLS (HTTP Live Streaming)** or **MPEG-DASH**.

- **How:** The FFmpeg workers will chunk the video into tiny 3-to-5 second `.ts` segments and generate a master `.m3u8` manifest file.
- **Why:** This allows the client-side video player to dynamically switch between 1080p and 360p mid-stream depending on the user's fluctuating network bandwidth, completely eliminating buffering.

### 2. Compute Cost Optimization (AWS Spot Instances)

Video transcoding is extremely CPU-heavy and expensive.

- **How:** Because our worker pipeline is fully decoupled via BullMQ and natively supports retries, we can transition our ECS Fargate workers to run on **AWS Spot Instances**.
- **Why:** Spot instances use spare AWS cloud capacity at a steep discount. If AWS interrupts a worker node, the job simply fails, returns to the BullMQ queue, and is instantly picked up by a different worker. This simple infrastructure change can reduce our monthly compute bill by up to 70%.

### 3. VP9 / AV1 Multi-Codec Output

**Current state:**
The pipeline outputs H.264 only — maximum compatibility,
fastest encode time, but highest CDN bandwidth cost.

**Future improvement:**
Add VP9 and/or AV1 transcoding as additional output variants
post-launch once worker infrastructure is stable.

- **VP9** — 30–40% better compression than H.264,
  wide browser support (Chrome, Firefox, Android)
- **AV1** — 50% better compression than H.264,
  growing device support, royalty-free

Modern browsers use the manifest to select the best codec
the device supports — H.264 as universal fallback,
VP9/AV1 for supported devices.

**Trade-off:** AV1 encoding is 10–50x slower than H.264.
This would require dedicated high-CPU worker pools
and longer transcoding queues — justified post-launch
when CDN costs become significant.

### 5. Raw Video Lifecycle Management

**Current state:**
Raw videos remain in the S3 Raw Bucket indefinitely
after processing completes.

**Future improvement:**
Configure **S3 Lifecycle Rules** to automatically:

- Archive raw videos to **AWS Glacier** after 7 days
  (90% cost reduction vs S3 Standard)
- Permanently delete raw videos after 30 days
  (raw file is no longer needed once transcoding is done
  and processed versions are confirmed healthy)

**Why this matters:**
At 2,500 uploads/day × 500MB = 1.25 TB/day of raw storage.
After 30 days without lifecycle rules that is 37.5 TB
of raw video sitting in expensive S3 Standard storage.
Glacier archival at day 7 reduces that cost significantly.

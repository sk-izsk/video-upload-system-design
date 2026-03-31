# Video Uploading System Design - 2

> **Source Video:** https://youtu.be/jPKTo1iGQiE?si=-timWaaVCIH3mzKh

---

## Challenges

### Reliability

- Video gets corrupted in storage
- A single video can be seen by thousands of viewers simultaneously
- Scale estimates:
  - 1 billion daily active users
  - Each user watches 5 videos per day
  - Every 100 users → 1 user uploads a video
  - That makes **5B video views/day** and **50M video uploads/day**
  - Among 50M uploads, top **5% will be viral** and get **90% of views**

### Availability vs Consistency

- We need to **favour availability over consistency**
- Example:
  - Every time I reload YouTube, regardless of anything,
    I must get a `200` response and see videos listed
  - For that we can sacrifice a little consistency
  - Example: someone I subscribed just uploaded a video
    1 second before I reload — it might not show up in my feed
  - That is acceptable
- **Why does this happen?**
  - We have multiple storage systems
  - Data coming from a storage node that doesn't have
    the most up-to-date data yet
  - After a few seconds it will sync with other storage nodes
  - Storage systems favour **availability over consistency** — crucial
- We need to **minimize latency** as much as possible
  - Ideally the moment a user clicks a video it starts playing
  - Even without a stable internet connection

---

## Step 1 — Uploading

- Need a **load balancer** to propagate and handle
  50M uploads across different servers
  - Apply **rate limiting** at the load balancer level
  - Prevent users from spamming with unrealistic upload volumes

- Once video is uploaded it goes into **object storage**
  (AWS S3 bucket)
  - More suitable for large files like media and videos

- Along with the video we also store its **metadata**:
  - Title
  - Description
  - Tags
  - User ID of the uploader

### Database for Metadata — NoSQL (MongoDB)

- **Why MongoDB?**
  - Video metadata needs to be **read very frequently**
  - NoSQL is better optimized for this use case
  - We can reference the actual video file in object storage
- **Collections:**
  - `videos` collection → all info about each video
  - `users` collection → all user info
- **No joins needed**
  - When a user watches a video we don't need SQL-style joins
  - We can **store duplicate info** in MongoDB for faster reads
  - Example: when a video plays, it shows the uploader's
    profile picture — we can store that profile picture
    directly in the video document as duplicate data
  - Avoids expensive cross-table joins → faster reads

### Denormalization Trade-off

- **Benefit:** Reads are faster — no joins across tables
- **Caveat:** If a user uploads a new profile picture,
  it needs to be updated **everywhere** it was duplicated
- **Why it's acceptable:**
  - Uploading a new profile pic is far less frequent
    than uploading or watching videos
  - We **prefer reads over writes**
  - With denormalized data, reads are faster in NoSQL
- **How we handle updates:**
  - Profile picture updates can be done **asynchronously**
  - We don't need to update immediately
  - Example: Google gives a disclaimer that profile picture
    changes may take a few hours to appear everywhere

---

## Step 2 — Encoding

- We need encoding to **reduce the size** of the raw video
  file to save storage costs
- Encoding is a **long, CPU-intensive process** that needs
  to be optimized

### Message Queue

- To solve the bottleneck we use a **message queue**
- Decouples the upload from the encoding process

### Capacity Estimate (Rough)

| Parameter | Value |
|-----------|-------|
| Daily uploads | 50M / day |
| Uploads per second | ~500 / sec |
| Workers needed | ~30,000 workers |

- For encoding, jobs are sent to dedicated encoding servers
  (multiple servers that only handle encoding)
- Once encoded, the output goes to **object storage reliably**

---

## Step 3 — Watching Video

- We want **reads to be as fast as possible**
  and **latency as low as possible**
- We send **small chunks** of video rather than waiting
  for the full file to load
- When a user clicks a video, a **small initial chunk**
  loads instantly to avoid buffering at the start

### Seeking Behaviour

- If a user skips to a specific portion:
  - Player requests that specific segment
  - Loads from that point forward in chunks
  - Avoids buffering

### Caching Strategy

- We need **caching** for encoded video files
- Distributed around the world for low latency
- Video stored as close as possible to end users
- Use **CDN services** for this

### Metadata Caching

- Users get metadata from a **cache layer**
  that polls directly from the NoSQL database
- Prioritizes **popular/viral videos** in cache

### Streaming Protocol

| Protocol | Use Case | Notes |
|----------|----------|-------|
| TCP | On-demand video streaming | Low latency, reliable, no missed frames |
| UDP | Live streaming | Faster but can miss frames |

- **TCP** is used for on-demand streaming:
  - Minimizes latency
  - Guarantees reliability — no missed frames
- **UDP** is better suited for live streaming
  where some frame loss is acceptable

---

## YouTube Implementation
*(Based on creator's assumption)*

- YouTube originally used **MySQL**
  - MongoDB did not exist back then
- They created **read-only replicas**
  - System was heavily read-biased
- They introduced **sharding with MySQL**
  to scale horizontally
- They built a new engine called **Vitess**
  - Website: https://vitess.io
  - Acts as a **middleware layer** between the
    application server and the database
  - **Goal:** Application layer does not need to know
    anything about the database layer
  - All **sharding and routing logic** lives inside Vitess
  - Application just queries Vitess as if it's a
    single database
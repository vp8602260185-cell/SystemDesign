# Uploading and Serving Large Files: Revision Notes

> **Note:** The AlgoMaster lesson is behind a paywall (only the intro was visible), so these notes are written mainly from **general system design knowledge**. From the page itself I could confirm only the framing: files of hundreds of MB to several GB (videos, backups, design files); routing them through normal application servers ties up resources and makes uploads fragile on slow connections; and the example problems (Dropbox/Google Drive, YouTube, WhatsApp/Instagram, S3). Structure and examples may differ from the course. Numbers are illustrative.

---

## 1. Where this pattern shows up

| Problem | Why files get large |
|---|---|
| Dropbox / Google Drive | Users upload and sync multi-GB files |
| YouTube | Large video uploads that must be processed and served to millions |
| WhatsApp / Instagram | Photos and videos over slow, unstable mobile networks |
| Object storage (S3) | The whole service stores and serves files of any size |

- A normal API request is a few KB of JSON. A large file is **thousands to millions of times bigger**, and that changes the design.

## 2. Why large files are hard

- **Long-lived connections** tie up app server threads/connections for minutes.
- **Bandwidth and memory:** proxying a 5 GB file through an app server uses its network and buffers, so a few uploads can saturate it.
- **Unreliable networks:** a failure at 95% of a single big request means starting over.
- **Timeouts and size limits** at load balancers, gateways, and web servers.
- **Slow, distant users** get poor download speed from a single origin.
- **Cost:** large transfers and storage add up (egress bandwidth is often the biggest cost).
- **Processing:** video transcoding, thumbnails, virus scanning take time and need async handling.

> **Golden rule:** keep large file bytes **off your application servers**. App servers handle **metadata and authorization**; the **file bytes go directly to/from object storage and a CDN**.

## 3. The basic (bad) approach

Client sends the whole file to the app server, which forwards it to storage.

Problems: app server is a bottleneck, double the bandwidth (in and out), timeouts, no resume, scales poorly.

## 4. Direct upload with pre-signed URLs (the standard answer)

1. Client asks the app server: "I want to upload `video.mp4` (size, type)."
2. App server **authenticates and authorizes**, creates a metadata record (status = `pending`), and requests a **pre-signed URL** from object storage (S3 etc.).
3. App server returns the URL to the client.
4. Client **uploads directly to object storage** using the URL.
5. Storage confirms completion, and the system **marks the file as `uploaded`** (via a client callback or a **storage event notification**) and triggers processing.

Why it works:
- App servers never carry the file bytes.
- Object storage is built to scale for this.
- The pre-signed URL is **temporary** (e.g. expires in 15 minutes), **scoped to one object**, and limited to one operation (PUT).
- Metadata (owner, name, size, status, storage key) lives in your DB.

Safeguards:
- Restrict allowed **content type and max size** in the signed request.
- Use **random storage keys** (not user-supplied names) to avoid overwrites and path tricks.
- Do not trust the client's "upload finished" message alone; verify via storage events or check the object exists.

## 5. Multipart / chunked upload

- Split the file into **chunks** (e.g. 5-100 MB each) and upload each separately.
- Flow (S3 multipart style):
  1. **Initiate** the upload, get an upload ID.
  2. Get a pre-signed URL **per part**.
  3. Upload parts, **in parallel**.
  4. **Complete** the upload with the list of part numbers + ETags; storage assembles the object.
- Benefits:
  - **Retry only failed chunks**, not the whole file.
  - **Parallel upload** uses available bandwidth better.
  - Can pause and resume.
  - Works around single-request size limits (e.g. S3 single PUT limit is 5 GB; multipart allows up to 5 TB).
- Trade-offs: more complexity (tracking parts), and incomplete uploads need **cleanup** (lifecycle rules to abort stale multipart uploads, since they consume storage).
- Chunk size: bigger chunks mean fewer requests but more lost work on failure; smaller chunks mean more overhead.

## 6. Resumable uploads

- The system **remembers which chunks arrived**, so an interrupted upload continues where it stopped.
- Client asks "which parts do you have?" (list parts), then uploads only the missing ones.
- Examples: tus protocol, Google resumable upload API, S3 multipart with ListParts.
- Persist upload state (upload ID, completed parts) on the client and server so it survives app restarts.
- Essential for **mobile and flaky networks**.

## 7. Integrity and security

- **Checksums** (MD5 / SHA-256 / CRC32C) per chunk and for the whole file to detect corruption; storage can verify on upload.
- **Virus/malware scanning** after upload, before making the file available (keep status `scanning` until clean).
- **Validate content type** by inspecting the file, not just the extension.
- **Access control:** private by default; downloads via signed URLs or authenticated CDN.
- **Encryption:** in transit (TLS) and at rest (server-side, or client-side for end-to-end privacy).
- **Quota and rate limits** per user to prevent abuse and runaway storage cost.

## 8. Post-upload processing (async)

- Do not make the user wait. After the upload completes:
  1. A storage event goes to a **queue** (SQS / Kafka).
  2. **Workers** do the processing: virus scan, thumbnails, image resize, video **transcoding** into multiple resolutions/formats, metadata extraction, text extraction/indexing.
  3. Update status in the DB (`uploaded` -> `processing` -> `ready` / `failed`).
  4. Notify the user (push, WebSocket, polling a status endpoint).
- Make workers **idempotent** and use **retries + dead-letter queues**.
- For huge jobs (video), split into **segments** processed in parallel.

## 9. Serving (downloading) large files

**Use a CDN in front of object storage**
- Files are cached at edge locations near users: lower latency, less load and egress from origin.
- Best for **popular, public, repeatedly requested** content.
- Set proper `Cache-Control`; use versioned URLs for updates.

**Private files**
- **Signed URLs / signed cookies**: time-limited access to a specific file; works with CDN and object storage.
- App server checks permissions, then returns the signed URL; bytes flow from storage/CDN directly.

**HTTP range requests**
- Client requests a **byte range** (`Range: bytes=0-1048575`), and the server replies **206 Partial Content**.
- Enables **resume** of interrupted downloads, **parallel download** of chunks, and **seeking** in video/audio.

**Other techniques**
- **Compression** where useful (text/JSON; already-compressed media gains little).
- **Multiple regions / replication** of storage for global users.
- **Storage tiering:** hot data in standard storage; older/rare files moved to cheaper tiers (infrequent access, archive) with lifecycle rules.
- For streaming video, use **adaptive bitrate streaming** (HLS/DASH): see the media streaming lesson.

## 10. Metadata design

- Keep the **file bytes in object storage** and the **metadata in a database**.

| Field | Purpose |
|---|---|
| `file_id` | Primary key |
| `owner_id` | Access control |
| `name`, `size`, `content_type` | Basic info |
| `storage_key` | Location in object storage |
| `status` | pending / uploaded / processing / ready / failed |
| `checksum` | Integrity / dedup |
| `created_at`, `updated_at` | Auditing |
| `version`, `parent_id`/`folder_id` | Versioning and hierarchy (Drive-style) |

## 11. Advanced ideas (mention if time allows)

- **Deduplication:** hash chunks/files (content-addressable storage) and store identical content once. Saves a lot of storage in Dropbox-style systems. Check hash first and skip the upload if it already exists.
- **Delta sync / chunk-level sync:** when a large file changes, upload only the **changed chunks**.
- **Resumable + background upload** on mobile (OS background transfer APIs).
- **Upload acceleration:** upload to the nearest edge/region (e.g. S3 Transfer Acceleration) then route internally.
- **Client-side compression or resizing** (e.g. shrink images before upload).
- **Bandwidth throttling** to avoid saturating the user's connection.

## 12. Trade-offs to state

| Decision | Benefit | Cost |
|---|---|---|
| Direct upload (pre-signed URL) | App servers stay light, scales well | More client logic, need completion verification |
| Smaller chunks | Cheap retries, finer resume | More requests and tracking overhead |
| Larger chunks | Less overhead | More work lost per failure |
| CDN for downloads | Low latency, less origin load | Cache invalidation, cost, privacy care |
| Async processing | Fast response to user | Status tracking, eventual availability |
| Deduplication | Large storage savings | Hashing cost, privacy concerns across users |

## 13. Example: design YouTube-style upload

1. Client requests an upload session; app server authenticates and creates the video record (`pending`).
2. Server starts a **multipart upload** and returns **pre-signed URLs per chunk**.
3. Client uploads chunks **in parallel**, retries failures, resumes if interrupted.
4. Client (or storage event) signals completion; server verifies and completes multipart, marks `uploaded`.
5. Event goes to a **queue**; **transcoding workers** produce multiple resolutions and thumbnails; scan content.
6. Status becomes `ready`; user is notified.
7. Viewers get video **segments from the CDN** (adaptive bitrate); private videos use signed URLs.
8. Old/rare videos move to cheaper storage tiers.

## 14. Interview approach (step by step)

1. **Clarify:** max file size, upload vs download heavy, network quality (mobile?), public or private, processing needed, global users?
2. **Estimate:** daily uploads, average size, total storage growth, bandwidth.
3. **Say the golden rule:** bytes bypass app servers; metadata stays in the DB.
4. **Upload path:** pre-signed URLs, multipart, parallel, resumable.
5. **Integrity and security:** checksums, scanning, access control.
6. **Async processing** with a queue and status tracking.
7. **Download path:** CDN, signed URLs, range requests.
8. **Optimizations:** dedup, tiering, delta sync, regional storage.
9. **Failure cases:** abandoned multipart uploads, retries, partial failures, cleanup.

---

## Quick-recall cheat sheet

- **Keep large bytes off app servers.** App = metadata + auth; storage/CDN = bytes.
- **Pre-signed URL** = temporary, scoped permission to upload/download directly.
- **Multipart upload:** chunks, in parallel, retry only failed ones, then complete.
- **Resumable:** track uploaded parts, continue from where it stopped (mobile!).
- Verify with **checksums**; **scan** before making files available.
- Don't trust the client's "done"; use **storage events**.
- **Async processing** via queue + workers; status: pending, uploaded, processing, ready, failed.
- **CDN + signed URLs** for serving; **Range requests (206)** for resume, seeking, parallel download.
- Clean up **abandoned multipart uploads** with lifecycle rules.
- Extras: **dedup** (content hash), **delta sync**, **storage tiering**.
- Always state trade-offs: complexity vs scalability vs cost vs latency.

---

## My Notes / Questions

-
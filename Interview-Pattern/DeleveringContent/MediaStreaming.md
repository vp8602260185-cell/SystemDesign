# Streaming Video and Audio: Revision Notes

> **Note:** The AlgoMaster lesson is behind a paywall (only the intro was visible), so these notes are written mainly from **general system design knowledge**. From the page itself I could confirm only the framing: delivering huge amounts of data to millions of concurrent viewers over networks from fast Wi-Fi to unreliable mobile; videos should start quickly, adapt to changing network conditions, and keep playing without constant buffering; and the lesson covers adaptive quality and delivery at scale. Structure and examples may differ from the course. Numbers are illustrative.

---

## 1. Where this pattern shows up

| System | Streaming angle |
|---|---|
| YouTube, Netflix | On-demand video to millions of viewers |
| Spotify, Apple Music | On-demand audio, offline downloads |
| Twitch, YouTube Live | **Live** streaming with low delay |
| Zoom, Google Meet | Real-time video calls (different tech: WebRTC) |
| Social apps (TikTok, Instagram) | Short video, fast start, heavy prefetching |

## 2. Goals and what makes it hard

- **Fast start** (low time-to-first-frame).
- **Smooth playback** (minimal buffering/stalls).
- **Best quality the network allows**, adapting as conditions change.
- **Scale:** millions of concurrent viewers, very high bandwidth.
- **Cost:** bandwidth (egress) and storage dominate the bill.
- Hard parts: video files are huge, viewer networks vary and fluctuate, devices differ (phones, TVs, browsers), and popularity is very uneven.

Key metrics: **startup time**, **rebuffering ratio**, **average bitrate/quality**, **playback failures**.

## 3. Why you do not just serve one big file

- Downloading a whole multi-GB file first means a long wait before playback.
- One fixed quality fails on slow networks (buffering) and wastes quality on fast ones.
- Seeking would require re-downloading.
- So: **break video into small segments**, **encode multiple qualities**, and let the **player pick** per segment.

## 4. Core pipeline (on-demand video)

1. **Upload** the original (large file upload pattern: pre-signed URL, multipart).
2. **Transcode** into multiple renditions (resolutions + bitrates) and codecs.
3. **Segment** each rendition into short chunks (about 2-10 seconds) and create a **manifest**.
4. **Store** segments and manifests in **object storage**.
5. **Distribute** through a **CDN**.
6. **Player** fetches the manifest, then downloads segments, choosing quality adaptively.

## 5. Transcoding

- Convert the source into multiple **resolutions** (240p ... 1080p, 4K) and **bitrates**.
- Multiple **codecs** (H.264 for wide compatibility; H.265/HEVC, VP9, AV1 for better compression; AAC/Opus for audio) and container formats.
- It is **CPU-heavy and slow**, so run it **asynchronously** with a **job queue + worker fleet**.
- **Parallelize:** split the video into segments, transcode each in parallel (e.g. DAG/pipeline: split, transcode, merge, package), then assemble.
- Also produce thumbnails, preview clips, captions/subtitles, audio tracks (multiple languages).
- Make jobs **idempotent**, **retry** failures, use **dead-letter queues**, track status (`uploaded` -> `processing` -> `ready`).
- Optimization: **per-title encoding** (tune the bitrate ladder for each video's complexity) saves bandwidth.
- Make the video playable at a **lower quality first**, then add higher renditions later, for faster publishing.

## 6. Adaptive bitrate streaming (ABR)

- The same content exists at several quality levels (the **bitrate ladder**), each cut into segments of the same duration.
- The **player measures** download speed and buffer level, then picks the best quality for the **next segment**. Quality goes up or down smoothly during playback.
- Mostly **client-driven**: servers are plain HTTP file servers, which makes **CDN caching easy**.
- Example ladder:

| Resolution | Typical bitrate |
|---|---|
| 240p | about 0.3 Mbps |
| 480p | about 1 Mbps |
| 720p | about 2.5-3 Mbps |
| 1080p | about 5 Mbps |
| 4K | about 15-25 Mbps |

- Player logic: bandwidth estimate + **buffer level** (low buffer means switch down to avoid stalls; healthy buffer means try higher quality), avoid flapping between levels.

## 7. Streaming protocols

| Protocol | Notes |
|---|---|
| **HLS** (HTTP Live Streaming, Apple) | Most widely supported; `.m3u8` playlists, `.ts` or fMP4 segments |
| **MPEG-DASH** | Open standard; `.mpd` manifest; common on Android/web/TVs |
| **CMAF** | Common segment format usable by both HLS and DASH (less duplicate storage) |
| **Progressive download** | Plain file over HTTP with range requests; simple but no adaptation |
| **RTMP / SRT** | Ingest from broadcasters in live streaming |
| **WebRTC** | Ultra-low latency (sub-second), calls and interactive streams; harder to scale |

- Both HLS and DASH use **HTTP**, so they work through firewalls and benefit from **standard CDNs**.

## 8. Manifest and segments

- **Manifest/playlist** lists available renditions and the URLs of segments.
- **Master playlist** lists the quality variants; **media playlist** lists segments for one variant.
- **Segment length trade-off:**
  - Shorter (2-4 s): faster quality switching, lower live latency, more requests and overhead.
  - Longer (6-10 s): fewer requests and better compression efficiency, slower adaptation and higher latency.
- **Seeking:** the player jumps to the segment containing the target time.
- Segments start with a **keyframe (I-frame)** so each can be decoded independently.

## 9. Delivery: CDN is the key

- Video bandwidth is enormous; **serve almost everything from CDN edges**, not origin.
- Because segments are **static, immutable files**, they cache very well (long TTLs, versioned paths).
- **Tiered caching:** edge, regional/mid-tier, origin shield. This reduces origin load.
- **Popularity is skewed:** a small set of videos gets most views. Cache popular content at the edge; the long tail is served from origin or regional caches.
- **Pre-positioning / pre-warming:** push expected-popular content (a new release) to edge locations ahead of time. Netflix does this with its own **Open Connect** appliances inside ISPs.
- Multi-CDN for resilience and cost; **geo-routing** to the nearest healthy edge.
- Use **signed URLs/cookies/tokens** for access control; **DRM** (Widevine, FairPlay, PlayReady) for protected content.

## 10. Storage

- **Object storage** (S3-like) for original, renditions, segments, thumbnails.
- Keep **originals** (for re-encoding to new codecs) and **renditions**.
- **Tiering:** hot or popular content in fast storage; old or rarely watched content in cheaper tiers; consider dropping rarely used renditions.
- Metadata (title, owner, status, rendition URLs, duration) in a **database**; search in a search index; view counts/watch history via separate pipelines.

## 11. Audio streaming specifics (Spotify-style)

- Audio files are much smaller (about 100-320 kbps), so the pipeline is simpler: several bitrates/codecs (AAC, Ogg Vorbis, Opus), segmented or progressive streaming, adaptive quality on poor networks.
- Heavy use of **prefetching/buffering the next track** for gapless playback.
- **Offline downloads** (encrypted, license-checked).
- Catalog is smaller than video, so **very high cache hit ratio** is easy.

## 12. Live streaming

- Flow: broadcaster -> **ingest** (RTMP/SRT) -> **transcode in real time** -> **package** into short segments -> **CDN** -> viewers.
- **Latency** budget: standard HLS/DASH about 10-30 s; **low-latency HLS/DASH** about 2-5 s; **WebRTC** under 1 s (but costly to scale).
- Trade-off: lower latency means smaller segments or chunked transfer, so less buffer and a higher stall risk.
- Real-time transcoding needs capacity planning and low-latency pipelines.
- **Thundering herd:** a huge audience requests the **newest segment** at the same moment. CDN **request collapsing** (many requests coalesced into one origin fetch) is essential.
- Add **DVR/rewind** by retaining recent segments; convert the live stream to **VOD** afterward.
- Chat/reactions use the real-time update pattern (WebSockets, pub/sub).

## 13. Player-side techniques

- **Buffering:** keep several segments ahead; start playback after the first segment or two for fast start.
- **Prefetch** the first segment of the next video/episode (short-form feeds).
- **Start at lower quality**, then ramp up, to get a fast start.
- **Retries and fallback** to another CDN/edge on failures.
- Handle **seek**, **pause**, **resume position** (store watch progress server-side).
- Report **QoE telemetry** (startup time, stalls, bitrate switches) to monitoring.

## 14. Example: design Netflix/YouTube-style streaming

1. Upload original to object storage (multipart, pre-signed URLs).
2. Event goes to a **queue**; a **transcoding pipeline** splits, encodes into a bitrate ladder with multiple codecs, packages into HLS/DASH segments + manifests, and generates thumbnails and subtitles.
3. Segments and manifests go to **object storage**; metadata DB marks video `ready`.
4. A client asks the **API** for the video: the server checks permissions, returns the **manifest URL** (signed) and DRM license info.
5. Player downloads the manifest, then segments from the **nearest CDN edge**, adapting quality using ABR.
6. Popular videos stay cached at the edge; the new releases are **pre-warmed**.
7. Watch progress and analytics are sent asynchronously to **Kafka**, then to the processing pipeline (recommendations, trending, billing).

## 15. Capacity example (interview math)

- 10M concurrent viewers x 3 Mbps average = **30 Tbps** of egress. Impossible from one origin, so it must be served from CDN/edge.
- Storage: 500 hours of video uploaded per minute (YouTube scale) x about 5-10 renditions means petabytes per day. Storage and encoding cost drive design choices (tiering, per-title encoding, newer codecs like AV1).
- Always point out **bandwidth cost** as the main driver.

## 16. Trade-offs to state

| Decision | Benefit | Cost |
|---|---|---|
| More renditions/codecs | Better quality and device coverage | More transcoding time and storage |
| Newer codecs (AV1) | Up to ~30-50% bandwidth saving | Heavy encoding cost, limited device decode support |
| Short segments | Fast adaptation, lower live latency | More requests, lower encoding efficiency |
| Long segments | Efficient, fewer requests | Slower adaptation, higher latency |
| Pre-warming CDN | Great cache hit for launches | Wasted storage if prediction is wrong |
| Lower latency live | More interactive | Higher stall risk, more cost |
| Transcode everything upfront | Instant playback at all qualities | High compute/storage for rarely watched videos (consider on-demand/lazy encoding for the long tail) |

## 17. Interview approach (step by step)

1. **Clarify:** on-demand vs live, video vs audio, scale (concurrent viewers), global or regional, latency tolerance, DRM, devices, offline support.
2. **Estimate:** uploads/day, storage, peak concurrent viewers, egress bandwidth.
3. **Upload and processing:** large-file upload, async transcoding pipeline, segments + manifest.
4. **Playback:** HLS/DASH with **adaptive bitrate**, explain how the player chooses quality.
5. **Delivery:** CDN, tiered caching, pre-warming, signed URLs.
6. **Storage and metadata:** object storage + DB, tiering.
7. **Live (if asked):** ingest, real-time transcode, low-latency options, request collapsing.
8. **Reliability and QoE:** multi-CDN, retries, monitoring (startup time, rebuffering).
9. **Trade-offs:** quality vs cost vs latency.

---

## Quick-recall cheat sheet

- **Never serve one big file.** Transcode into a **bitrate ladder**, cut into **short segments**, publish a **manifest**.
- **ABR:** the player picks quality per segment using bandwidth + buffer level.
- **HLS and DASH** run over plain **HTTP**, so they are **CDN-friendly**. CMAF unifies segment formats.
- **Transcoding** is heavy: async queue + parallel workers, split by segments.
- **CDN does the heavy lifting**; tiered caching; pre-warm popular content; popularity is skewed.
- Bandwidth/egress is the biggest cost (10M viewers x 3 Mbps = 30 Tbps).
- **Live:** ingest (RTMP/SRT), real-time transcode, short segments, CDN request collapsing; WebRTC for sub-second latency.
- Shorter segments = lower latency but more overhead.
- Audio = same idea, smaller files, prefetch for gapless playback, offline downloads.
- **DRM + signed URLs** protect content.
- Measure **startup time, rebuffering ratio, bitrate, failures**.

---

## My Notes / Questions

-
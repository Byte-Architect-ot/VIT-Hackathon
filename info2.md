# SatyaBot — Comprehensive Technical Interview & Architecture Guide

This guide provides an exhaustive, code-grounded walkthrough of **SatyaBot** for technical, system-design, and implementation interviews. It covers:
- **Exact end-to-end resolution of a single query** (from user message to final rendered verdict)
- **Complete image & OCR handling pipeline** (WhatsApp, Telegram, `Sharp`, and `Tesseract.js`)
- **Deep dive into how Redis is implemented** (connection lifecycle, key schemas, TTLs, atomic counters, fail-open behavior, and production fixes)
- **Every individual service explained clearly** (*how it works* + *why we chose this approach*)
- **Code-level implementation Q&A, optimization/scaling strategies, and failure-mode handling**

---

## Table of Contents

- [1. Elevator Pitches (30s, 2m, Whiteboard)](#1-elevator-pitches-30s-2m-whiteboard)
- [2. End-to-End Query Resolution Flow (Start to Finish Walkthrough)](#2-end-to-end-query-resolution-flow-start-to-finish-walkthrough)
- [3. How Images Are Handled (Complete Multimodal OCR Pipeline)](#3-how-images-are-handled-complete-multimodal-ocr-pipeline)
  - [3.1 Image Ingestion: WhatsApp (`wtsp.js` & `webhookController.js`)](#31-image-ingestion-whatsapp-wtspjs--webhookcontrollerjs)
  - [3.2 Image Ingestion: Telegram (`telegram-bot.js` & `webhookController.js`)](#32-image-ingestion-telegram-telegram-botjs--webhookcontrollerjs)
  - [3.3 Upload Gate & Multer Configuration (`ocr.routes.js`)](#33-upload-gate--multer-configuration-ocrroutesjs)
  - [3.4 Local OCR Engine (`localOcrService.js`) — Step by Step](#34-local-ocr-engine-localocrservicejs--step-by-step)
  - [3.5 Confidence Thresholds Across Channels](#35-confidence-thresholds-across-channels)
- [4. How Redis Is Implemented (Complete Deep Dive)](#4-how-redis-is-implemented-complete-deep-dive)
  - [4.1 Connection & Reconnection Strategy (`redis.js`)](#41-connection--reconnection-strategy-redisjs)
  - [4.2 Key Namespaces, TTLs & Data Operations (`cacheService.js`, `constants.js`)](#42-key-namespaces-ttls--data-operations-cacheservicejs-constantsjs)
  - [4.3 Pre-Warming Redis via `seedCache.js`](#43-pre-warming-redis-via-seedcachejs)
  - [4.4 Trending Calculation & Admin Hydration](#44-trending-calculation--admin-hydration)
  - [4.5 Fail-Open Resilience & Redis Bottlenecks/Fixes](#45-fail-open-resilience--redis-bottlenecksfixes)
- [5. Every Individual Service Explained (How It Works & Why This Approach)](#5-every-individual-service-explained-how-it-works--why-this-approach)
  - [5.1 `VerificationController` — 4-Tier Resolution Funnel](#51-verificationcontroller--4-tier-resolution-funnel)
  - [5.2 `DatasetService` & `importDataset.js` — Grounded Fact-Check Corpus](#52-datasetservice--importdatasetjs--grounded-fact-check-corpus)
  - [5.3 `hashGenerator.js` — Deterministic Claim Fingerprinting](#53-hashgeneratorjs--deterministic-claim-fingerprinting)
  - [5.4 `ClusterService` & `Claim.js` — Paraphrase Reuse & Viral Velocity](#54-clusterservice--claimjs--paraphrase-reuse--viral-velocity)
  - [5.5 `LLMService` — Two-Stage Extraction & 3-Category Reasoning](#55-llmservice--two-stage-extraction--3-category-reasoning)
  - [5.6 `NewsService` — 6-Source Parallel OSINT Aggregator & 70/30 Fusion](#56-newsservice--6-source-parallel-osint-aggregator--7030-fusion)
  - [5.7 Multi-Channel Gateways (`wtsp.js`, `webhookController.js`, `telegram-bot.js`, Chrome Extension)](#57-multi-channel-gateways-wtspjs-webhookcontrollerjs-telegram-botjs-chrome-extension)
- [6. Code-Level Implementation Questions ("How Is This Done?")](#6-code-level-implementation-questions-how-is-this-done)
- [7. Optimization & Scaling Questions ("How Would You Optimize / Scale This?")](#7-optimization--scaling-questions-how-would-you-optimize--scale-this)
- [8. Failure Modes, Security & Behavioral Questions](#8-failure-modes-security--behavioral-questions)

---

## 1. Elevator Pitches (30s, 2m, Whiteboard)

### 30-Second Pitch
> "SatyaBot is a multi-channel fact-checking platform built for Indian WhatsApp, Telegram, and browser users. Instead of hitting an expensive LLM on every message, it resolves queries through a 4-tier funnel: a 26,232-record verified fact-check database, a Redis exact-hash cache, a MongoDB keyword cluster matcher, and finally a live RAG pipeline combining local English+Hindi Tesseract OCR, 6 parallel OSINT/news APIs, and Groq LLaMA-3.3 70B with bilingual English/Hindi output."

### 2-Minute Architecture Pitch
> "In India, misinformation spreads as recycled WhatsApp forwards and doctored news screenshots. Sending every forward straight to an LLM and external search APIs causes high latency and runaway API bills.
>
> SatyaBot solves this with **edge pre-filtering**, **tiered short-circuiting**, and **local OCR**:
> 1. **Edge Gateways** (`wtsp.js` on `:5001`, `telegram-bot.js` on `:8050`, and a Manifest V3 Chrome Extension) intercept greetings/empty inputs at zero cost and handle channel-specific formatting (1,500-char TwiML XML chunks vs. Telegram Markdown vs. DOM badges).
> 2. **Images** are downloaded by the gateway, preprocessed locally with `sharp` (grayscale, normalize, sharpen, bounded 2000px resize), and transcribed via `tesseract.js` (`eng+hin`) behind a concurrency queue cap of 10.
> 3. **Queries** hit `VerificationController`, which checks MongoDB's `$text` index of 26,232 fact-checks first, then a 16-char SHA-256 Redis cache (`claim:{hash}`), then MongoDB keyword `$and` regex clustering on `Claim` (tracking 10-minute viral `velocityScore`).
> 4. **Novel claims** trigger a 2-step LLM + OSINT pipeline: Groq `llama-3.3-70b-versatile` extracts a 5–10 word core claim, `NewsService` queries 6 sources simultaneously via `Promise.allSettled` (DuckDuckGo, Wikipedia, GDELT 2.0, NewsAPI, Trusted Site Search, Google Fact Check), and the LLM classifies the claim into `General Fact`, `Dynamic News`, or `Opinion` before fusing LLM confidence (70%) with source credibility (30%)."

---

## 2. End-to-End Query Resolution Flow (Start to Finish Walkthrough)

Let's trace **one concrete query** from the exact millisecond the user submits it until the answer appears on their screen.

Suppose a user on WhatsApp (or Telegram) forwards:
> `"BREAKING!! Curfew declared in Pune tonight due to riots, share with everyone!!"`

### Step 1: Channel Gateway Ingestion & Pre-Filtering (`wtsp.js` / `telegram-bot.js`)
1. Twilio sends an HTTP `POST http://<host>:5001/webhook` (`application/x-www-form-urlencoded`) containing `Body`, `From`, `ProfileName`, `NumMedia="0"`.
2. `wtsp.js` increments `stats.totalRequests` and checks edge short-circuits **before touching the backend**:
   - Is `NumMedia === 0` and `Body` a greeting (`hi`, `hello`, `namaste`, `hey`, `start`)? -> Returns Welcome TwiML immediately (`0` backend/DB/LLM calls).
   - Is `Body` empty and `NumMedia === 0`? -> Returns Help TwiML immediately.
   - Is `Body.toLowerCase() === 'sources'`? -> Reads `userSourcesCache.get(From)` and returns cached source URLs immediately.
3. Because this is a real claim (`textMessages++`), `wtsp.js` truncates text to `2000` chars (`userText.slice(0, 2000)`) and calls:
   ```http
   POST http://localhost:5000/api/verify/dataset
   { "text": "BREAKING!! Curfew declared in Pune tonight...", "userId": "whatsapp:+91...", "location": null }
   ```
   *(Note: The Chrome Extension calls `POST /api/verify` directly via `utils/api.js`, which starts at Step 4 below.)*

### Step 2: Express Middleware Stack (`server.js` & `verification.routes.js`)
1. `helmet()` sets security HTTP headers.
2. `cors()` attaches CORS headers (allowing the Chrome Extension origin).
3. `express.json({ limit: '10mb' })` parses the JSON payload.
4. Request logger writes `POST /api/verify/dataset` via Winston (`logger.info`).
5. `rateLimiter` (`express-rate-limit`) checks the caller's IP against `100 requests / 60,000 ms`. If exceeded, returns `429 RATE_LIMIT_EXCEEDED`.
6. `VerificationController.verifyWithDataset(req, res, next)` checks `!text || text.trim().length === 0` (returns `400 MISSING_TEXT` if empty).

### Step 3: Tier 1 — Historical Fact-Check Dataset Lookup (`datasetService.js`)
1. `datasetService.searchSimilarClaims(text, 3)` runs a MongoDB full-text query against `factcheckrecords`:
   ```js
   FactCheckRecord.find(
     { $text: { $search: claimText }, trustScore: { $gte: 75 } },
     { score: { $meta: 'textScore' } }
   ).sort({ score: { $meta: 'textScore' } }).limit(3)
   ```
2. **If a verified dataset record matches (`similarClaims.length > 0`):**
   - Picks `bestMatch = similarClaims[0]` and increments `usedInVerification` + `lastUsed` via `datasetService.recordUsage(bestMatch._id)`.
   - Inside a non-blocking `try/catch`, runs `llmService.extractClaim()` -> `newsService.fetchRelatedNews()` -> `llmService.verifyClaim()` to generate rich English + Hindi explanations and fresh corroborating links. (If enrichment fails, falls back cleanly to templated strings like `"This claim was fact-checked by ${bestMatch.factCheckSource}."`.)
   - Maps dataset labels (`FALSE` -> `FAKE`, `MISLEADING` -> `FAKE`, `TRUE` -> `TRUE`, else `UNVERIFIED`), prepends the dataset `factCheckLink` as a `high`-tier source, and immediately returns `200 OK` with `source: 'verified_dataset'`.
3. **If no dataset match is found (`similarClaims.length === 0`):**
   - Falls through to `return await this.verify(req, res, next);`.

### Step 4: Deterministic Fingerprinting (`hashGenerator.js`)
`verify()` normalizes the raw text so cosmetic differences produce the exact same fingerprint:
```text
Input:      "BREAKING!! Curfew declared in Pune tonight due to riots, share with everyone!!"
Lowercase:  "breaking!! curfew declared in pune tonight due to riots, share with everyone!!"
No punct:   "breaking curfew declared in pune tonight due to riots share with everyone"
Collapse:   "breaking curfew declared in pune tonight due to riots share with everyone"
SHA-256[:16]: e.g. "9f4b2c81a03e7d12" (first 16 hex chars = 64-bit hash)
```

### Step 5: Tier 2 — Exact Redis Cache Lookup (`cacheService.js`)
1. Calls `cacheService.get(claimHash)` -> Redis `GET claim:9f4b2c81a03e7d12`.
2. **If Cache HIT:**
   - Calls `cacheService.incrementTrending(claimHash)` -> `INCR trending:9f4b2c81a03e7d12` + `EXPIRE 600`.
   - Inserts an audit document into MongoDB `verifications` (`cacheHit: true`, `llmCalls: 0`, `newsApiCalls: 0`, 30-day TTL).
   - Returns `200 OK` with `{ ...cachedResult, cached: true, processingTime }`. Total latency: **a few milliseconds, 0 LLM calls, 0 News calls.**

### Step 6: Tier 3 — Paraphrase / Keyword Cluster Lookup (`clusterService.js`)
If Redis misses, `verify()` checks whether a *similarly worded* claim was already verified recently in MongoDB `claims`:
1. `clusterService._extractKeywords(text)` strips words `<= 3` chars and basic stopwords (`the`, `is`, `in`, `at`, `on`, `a`, `an`, `and`, `or`, `but`), taking up to **5 keywords**: e.g. `["breaking!!", "curfew", "declared", "pune", "tonight"]`.
2. `clusterService.findSimilarClaim(text)` queries `Claim.find({ $and: keywords.map(kw => ({ extractedClaim: { $regex: kw, $options: 'i' } })) }).sort({ createdAt: -1 }).limit(1)`.
3. **If Cluster HIT:**
   - Calls `similarClaim.incrementQuery()`, incrementing `queryCount` and (if `lastQueried` was `< 10` minutes ago) `velocityScore += 1`.
   - Maps `similarClaim.trustedContext` into `clusterSources`, warms Redis (`cacheService.set(claimHash, result)` for 1 hour so the exact new phrasing hits Redis next time), and returns `200 OK` with `{ ...result, clustered: true, processingTime }`.

### Step 7: Tier 4 — Live Claim Extraction, Parallel News Search & LLM Verification
If dataset, Redis, and cluster all miss, `verify()` executes the live 3-step RAG pipeline:

1. **Stage 7A — Core Claim Extraction (`llmService.extractClaim(text)`):**
   - Calls Groq (`llama-3.3-70b-versatile`, `max_tokens: 50`, `temperature: 0.2`) to strip conversational filler.
   - Example output: `"Curfew declared in Pune due to riots"`.
2. **Stage 7B — Parallel OSINT & News Retrieval (`newsService.fetchRelatedNews(extractedClaim)`):**
   - `_extractSearchKeywords()` strips 40+ stopwords and punctuation, keeping up to 6 search keywords: `"Curfew declared Pune due riots"`.
   - Fires **6 HTTP GET requests simultaneously** using `Promise.allSettled` (each bounded by a `6000 ms` Axios timeout):
     - DuckDuckGo Instant Answer (`api.duckduckgo.com`)
     - Wikipedia Search + REST Summary (`en.wikipedia.org`)
     - GDELT 2.0 Doc API (`ArtList`, `timespan: 7d`, `maxrecords: 5`)
     - Google NewsAPI (`newsapi.org/v2/everything`, restricted to 21 trusted domains)
     - DuckDuckGo Trusted Site Search (`site:reuters.com OR site:apnews.com OR site:bbc.com OR site:thehindu.com OR site:indianexpress.com OR site:ndtv.com OR site:pib.gov.in OR site:aljazeera.com`)
     - Google Fact Check Tools (`factchecktools.googleapis.com/v1alpha1/claims:search`)
   - Collects all `fulfilled` non-empty results, sorts by `credibilityTier` (`high: 3 > medium: 2 > low: 1`), deduplicates by lowercase URL/title, takes top `8`, and calculates `credibilityScore` (`0–100`).
3. **Stage 7C — Structured LLM Reasoning (`llmService.verifyClaim(extractedClaim, articles)`):**
   - Sends `USER_CLAIM` + `TRUSTED_CONTEXT` (`articles`) to Groq (`max_tokens: 800`, `temperature: 0.2`).
   - LLM classifies into `General Fact` | `Dynamic News` | `Opinion`, determines `TRUE` | `FAKE` | `UNVERIFIED` | `OPINION`, and returns strict JSON with `confidence_score`, `core_claim_extracted`, `explanation_english`, `explanation_hindi`, `suggested_action`, and `sources`.

### Step 8: Confidence Score Fusion & Source Merging (`verificationController.js`)
1. **Confidence Fusion:**
   - `General Fact`: `mergedConfidence = llmConfidence` (trusted parametric knowledge).
   - `Opinion`: `mergedConfidence = 0`.
   - `Dynamic News`: `mergedConfidence = Math.round(llmConfidence * 0.7 + newsCredibility * 0.3)`.
2. **Sources Merging:** Uses `newsService` URL-backed `newsSources` if non-empty; otherwise wraps LLM string references into `{ title, source, url: '', credibilityTier: 'high', apiSource: 'llm_reference' }`.

### Step 9: Persistence, Cache Write-Back & Audit Logging
1. **MongoDB `Claim` Upsert:** Saves/updates `claims` document keyed by `claimHash` with `clusterGroup: clusterService.generateClusterId(extractedClaim)`, `$addToSet: { regions: location || undefined }`, and 7-day TTL.
2. **Redis Write-Back:**
   - `cacheService.set(claimHash, finalResult)` -> `SETEX claim:<hash> 3600 <json>`
   - `cacheService.incrementTrending(claimHash)` -> `INCR trending:<hash>` + `EXPIRE 600`
3. **Audit Log:** Inserts a `Verification` record (`llmCalls: 2`, `newsApiCalls: trustedContext.sources.length`, `processingTime`, `cacheHit: false`, 30-day TTL).
4. **HTTP Response:** Returns `200 OK` JSON (`cached: false`).

### Step 10: Channel Formatting & Delivery
- **`wtsp.js`:** Caches `verificationResult.sources` in `userSourcesCache.set(From, ...)`, formats plain-text verdict + EN/HI explanations + IT Act 2000 alert (if `FAKE`), splits into `<= 1500`-char chunks at `\n\n`, escapes XML entities, and returns `Content-Type: text/xml` TwiML.
- **`telegram-bot.js`:** Caches `sources` in `userSourcesCache.set(userId, ...)`, updates `stats.averageProcessingTime`, formats Markdown, and sends via `bot.sendMessage(chatId, responseText, { parse_mode: 'Markdown' })`.
- **Chrome Extension:** `popup.js` renders the status banner (`status-true` / `status-fake` / `status-unverified`), animates the `%` confidence counter, populates English/Hindi tabs, and renders clickable tier-badged source cards.

---

## 3. How Images Are Handled (Complete Multimodal OCR Pipeline)

SatyaBot processes forwarded screenshots and news photos **without sending user images to any external Cloud Vision API**. Here is the exact flow across every stage:

```mermaid
flowchart LR
    subgraph Edge["1. Gateway Image Download"]
        WA_IMG["WhatsApp (Twilio)<br/>MediaUrl0 + Basic Auth (20s, <=10MB)"]
        TG_IMG["Telegram<br/>msg.photo[-1] or msg.document (15s)"]
    end

    subgraph Upload["2. Upload Gate (ocr.routes.js)"]
        MULTER["Multer memoryStorage()<br/>max 10 MB | filter: image/*"]
    end

    subgraph Pre["3. Sharp Preprocessing"]
        SHARP["greyscale() -> normalize() -> sharpen()<br/>-> resize(h <= 2000px, fit: 'inside')"]
    end

    subgraph OCR["4. Tesseract Worker (eng+hin)"]
        QUEUE{"processingQueue<br/>< 10?"}
        TESS["worker.recognize(buffer)<br/>eng.traineddata + hin.traineddata"]
        CLEAN["cleanExtractedText()<br/>Keep ASCII + Devanagari (U+0900..097F)"]
    end

    subgraph Gate["5. Quality Gate & Verify"]
        CONF{"Confidence &<br/>Length OK?"}
        VERIFY["Merge caption + OCR text<br/>-> POST /api/verify/dataset"]
    end

    WA_IMG & TG_IMG --> MULTER --> SHARP --> QUEUE
    QUEUE -- "No (>=10)" --> REJECT["Reject: Queue full"]
    QUEUE -- "Yes" --> TESS --> CLEAN --> CONF
    CONF -- "Pass" --> VERIFY
    CONF -- "Fail" --> RETRY["Ask user for clearer image"]
```

### 3.1 Image Ingestion: WhatsApp (`wtsp.js` & `webhookController.js`)
1. Twilio sends `NumMedia > 0`, `MediaUrl0`, and `MediaContentType0`.
2. Both `wtsp.js` (line 124) and `webhookController.js` (line 56) verify `MediaContentType0.startsWith('image/')`. Non-image media (video, audio, PDFs) is rejected immediately with a user-friendly message.
3. `downloadTwilioMedia(mediaUrl)` fetches the image as an `arraybuffer` (`maxContentLength: 10 * 1024 * 1024`, `timeout: 20000`) using **HTTP Basic Auth** (`username: TWILIO_ACCOUNT_SID`, `password: TWILIO_AUTH_TOKEN`), with a fallback to unauthenticated direct download if credentials are missing or rejected.
4. `wtsp.js` packages the `Buffer` into `FormData` (`filename: 'whatsapp-image.jpg'`, `contentType: 'image/jpeg'`) and posts to `POST /api/ocr/extract` (`timeout: 30000`). *(In `webhookController.js`, it calls `localOcrService.extractText(imageBuffer)` directly in-process.)*

### 3.2 Image Ingestion: Telegram (`telegram-bot.js` & `webhookController.js`)
1. `telegram-bot.js` accepts **two** image formats (`lines 261–262`):
   - **Compressed Photos (`msg.photo`):** Telegram sends an array of thumbnails/resolutions; the bot selects the **highest-resolution** element (`msg.photo[msg.photo.length - 1]`).
   - **Uncompressed Image Documents (`msg.document`):** Checked via `msg.document.mime_type?.startsWith('image/')` (important because users often forward high-res screenshots "as a file" to avoid compression).
2. `downloadTelegramImage(photo)` resolves the temporary signed file URL via `bot.getFileLink(photo.file_id)` and downloads it via Axios (`responseType: 'arraybuffer'`, `timeout: 15000`). *(In `webhookController.js`, `getTelegramFileUrl()` manually calls `https://api.telegram.org/bot<token>/getFile`.)*
3. Sends a `"typing"` indicator (`bot.sendChatAction(chatId, 'typing')`), then posts the `Buffer` as `FormData` to `POST /api/ocr/extract`.

### 3.3 Upload Gate & Multer Configuration (`ocr.routes.js`)
- `POST /api/ocr/extract` uses `multer({ storage: multer.memoryStorage(), limits: { fileSize: 10 * 1024 * 1024 } })`.
- **Why `memoryStorage()` instead of disk storage?** Images are ephemeral, never stored permanently for privacy, and `sharp` + `tesseract.js` accept raw `Buffer`s directly in RAM—avoiding disk I/O and temp-file cleanup bugs.
- Rejects non-`image/*` MIME types in `fileFilter` and missing files (`400 No image file provided`).

### 3.4 Local OCR Engine (`localOcrService.js`) — Step by Step
1. **Startup Initialization (`initialize()`):**
   - Called once during `server.js` boot (`await localOcrService.initialize()`) before `app.listen()`.
   - Calls `Tesseract.createWorker('eng+hin')`, loading [eng.traineddata](file:///D:/Finals/vit/satyabot-backend/eng.traineddata) (`~5.20 MB`) and [hin.traineddata](file:///D:/Finals/vit/satyabot-backend/hin.traineddata) (`~1.65 MB`) from disk.
   - Terminated cleanly via `worker.terminate()` on `SIGINT`/`SIGTERM`.
2. **Queue Backpressure (`extractText()`):**
   - Checks `if (this.processingQueue >= this.maxQueueSize)` (`10`). If full, rejects immediately (`error: 'Queue full'`) instead of queueing unbounded `Buffer`s in memory.
   - Increments `this.processingQueue++` and guarantees `this.processingQueue--` inside a `finally` block.
3. **Sharp Image Preprocessing (`preprocessImage()`):**
   ```js
   await sharp(imageBuffer)
     .greyscale()                         // Removes color noise from dark-mode/colored social cards
     .normalize()                         // Stretches contrast for faded/compressed forwards
     .sharpen()                           // Crisps blurred JPEG text edges
     .resize(null, 2000, {                // Caps height at 2000px to bound OCR CPU time
       withoutEnlargement: true,          // Never upscales small screenshots
       fit: 'inside'
     })
     .toBuffer();
   ```
   *(If `sharp` fails on an exotic format, it logs a warning and falls back to the raw `imageBuffer`.)*
4. **Recognition & Text Sanitization (`cleanExtractedText()`):**
   - Runs `await this.worker.recognize(processedImage)`.
   - Collapses whitespace (`/\s+/g -> ' '`) and strips OCR artifact symbols while preserving ASCII + **Devanagari Unicode** (`\u0900-\u097F`) and standard punctuation (`.,!?;:'"()-`).
   - Returns `{ text, confidence, success, processingTime, wordCount, languages: 'eng+hin' }`.

### 3.5 Confidence Thresholds Across Channels

| Component | Failure / Rejection Condition | Behavior When Triggered |
| :--- | :--- | :--- |
| `LocalOcrService` (`localOcrService.js:L100`) | `extractedText.length < 10 && confidence < 50` | Returns `{ success: false, text: '[OCR Failed - Image Unreadable]' }` |
| `wtsp.js` (`L143–L161`) | `!success \|\| text.length < 10` OR `confidence < 50` | Stops & asks user for clearer image; if `50 <= confidence < 70`, proceeds but appends `"Note: Text extraction accuracy may be limited."` |
| `webhookController.js` (`L71–L98`) | `!(success && text.length > 10)` OR `confidence < 60` | Stops & sends `Low OCR Confidence Warning` with the raw extracted text so user can verify/type manually |
| `telegram-bot.js` (`L188–L200`) | `!success \|\| text.trim().length < 10` OR `confidence < 40` | Stops & prompts user to send a clearer image or type the claim |

- **Caption Merging:** If the user sent a caption alongside the screenshot (e.g., `"Is this real?"` + image), both bots combine them: `${caption}\n\n[Extracted from image]: ${ocrResult.text}` (ignoring simple greetings in Telegram) before calling `/api/verify/dataset`.

---

## 4. How Redis Is Implemented (Complete Deep Dive)

Redis serves **two distinct roles** in SatyaBot: (1) **O(1) response caching** to eliminate redundant LLM/OSINT calls, and (2) **short-window trending velocity counting** for the admin dashboard.

### 4.1 Connection & Reconnection Strategy (`redis.js`)

Implemented in [satyabot-backend/src/config/redis.js](file:///D:/Finals/vit/satyabot-backend/src/config/redis.js) using `redis` (`^4.6.11`):

1. **Startup:** `server.js` awaits `connectRedis()` during boot (before `app.listen()`).
2. **Client Creation:**
   ```js
   redisClient = redis.createClient({
     host: process.env.REDIS_HOST || 'localhost',
     port: process.env.REDIS_PORT || 6379,
     password: process.env.REDIS_PASSWORD || undefined,
     socket: {
       reconnectStrategy: (retries) => {
         if (retries > 10) {
           logger.error('Redis: Max reconnection attempts reached');
           return new Error('Redis reconnection failed');
         }
         return retries * 500; // Linear backoff: 500ms, 1000ms, ..., 5000ms
       }
     }
   });
   ```
3. **Singleton Accessor:** `getRedisClient()` throws if `redisClient` wasn't initialized, preventing silent null usage.
4. **Important Interview Gotcha (v4 Config):** In `node-redis` v4, `host` and `port` belong inside `socket: { host, port }` (or `url: 'redis://...'`). Top-level `host`/`port` are ignored by v4—it works locally only because `node-redis` v4 defaults to `localhost:6379`. Pointing this out shows deep library familiarity!

### 4.2 Key Namespaces, TTLs & Data Operations (`cacheService.js`, `constants.js`)

Defined in [constants.js](file:///D:/Finals/vit/satyabot-backend/src/config/constants.js#L15-L23) and [cacheService.js](file:///D:/Finals/vit/satyabot-backend/src/services/cacheService.js):

| Namespace | Exact Key Format | Redis Type | Write Command | TTL | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Claim Cache** | `claim:{claimHash}` | String (JSON) | `client.setEx(key, ttl, JSON.stringify(data))` | `3,600s` (1 hr) live<br>`86,400s` (24 hr) seeded | Stores the complete verification JSON response (`status`, `confidence_score`, `explanation_english`, `explanation_hindi`, `sources`, etc.) |
| **Trending Counter** | `trending:{claimHash}` | String (Integer) | `client.incr(key)` + `client.expire(key, 600)` | `600s` (10 min) sliding | Counts how many times a claim was queried in an active 10-minute rolling window |
| **Cluster Prefix** | `cluster:` | *(Reserved)* | — | — | Declared in `constants.js` (`CACHE.PREFIX.CLUSTER`), currently unused because clustering runs in MongoDB `Claim` |

#### Exact Read/Write Flow in `CacheService`
- **`get(claimHash)`:** Calls `client.get('claim:' + claimHash)`. On hit, logs `Cache HIT` and returns `JSON.parse(cached)`.
- **`set(claimHash, data, ttl = CACHE.TTL)`:** Calls `client.setEx('claim:' + claimHash, ttl, JSON.stringify(data))`.
- **`incrementTrending(claimHash)`:** Called on **both** Redis cache hits (`verificationController.js:L140`) and fresh live verifications (`L261`). Executes `INCR` followed by `EXPIRE 600`.
- **`getTrending(limit = 10)`:** Scans `client.keys('trending:*')`, loops over every key calling `client.get(key)`, parses integer counts, sorts descending, and slices top `limit`.

### 4.3 Pre-Warming Redis via `seedCache.js`

Implemented in [src/scripts/seedCache.js](file:///D:/Finals/vit/satyabot-backend/src/scripts/seedCache.js):
- Queries MongoDB `FactCheckRecord` for up to **5,000** verified `TRUE` / `FALSE` records with `trustScore >= 80`.
- Upserts each into MongoDB `Claim` and calls `cacheService.set(record.claimHash, cacheData, CACHE.TTL * 24)` (**24-hour TTL = 86,400 seconds**).
- **Why?** Eliminates cold-start latency for the 5,000 highest-authority Indian misinformation claims immediately after deployment or Redis flush.

### 4.4 Trending Calculation & Admin Hydration

When `GET /api/admin/trending?limit=10` is called ([adminController.js](file:///D:/Finals/vit/satyabot-backend/src/controllers/adminController.js#L7-L47)):
1. Fetches top `(claimHash, queryCount)` pairs from Redis via `cacheService.getTrending(limit)`.
2. Hydrates each hash with `Claim.findOne({ claimHash })` from MongoDB to attach `extractedClaim`, `status`, `velocityScore`, `confidenceScore`, `lastQueried`, and `regions`.
3. Filters out `null` records (e.g., if a MongoDB `Claim` expired via its 7-day TTL while still hot, or wasn't persisted yet) and returns the ranked array.

### 4.5 Fail-Open Resilience & Redis Bottlenecks/Fixes

**Why SatyaBot won't crash if Redis fails mid-request:**
Every method in `CacheService` wraps Redis calls in `try/catch`, logs the error, and returns `null` (`get`), `false` (`set`, `incrementTrending`), or `[]` (`getTrending`). Thus, a Redis blip causes a **cache miss** (graceful degradation to MongoDB/LLM) instead of dropping user requests. *(Note: At boot time, `server.js` awaits `connectRedis()` in `startServer()` and exits with code 1 if Redis is unreachable on startup.)*

**4 Production Redis Optimizations to Mention in Interviews:**
1. **Replace `KEYS trending:*` with a Redis Sorted Set (`ZSET`):** `KEYS` blocks the single-threaded Redis event loop in $O(N)$ time. Replace with `ZINCRBY trending:claims 1 <claimHash>` and `ZREVRANGE trending:claims 0 9 WITHSCORES` ($O(\log N + K)$, 1 network round-trip instead of $1 + N$ calls).
2. **Make `INCR` + `EXPIRE` Atomic:** Currently `await client.incr(key)` and `await client.expire(key, 600)` are two separate commands; if the Node process crashes between them, the key lives forever without a TTL. Wrap them in a Redis `MULTI/EXEC` transaction or Lua script (`EXPIRE key 600 NX` / `GETEX` / Lua).
3. **Move `userSourcesCache` into Redis:** `wtsp.js`, `webhookController.js`, and `telegram-bot.js` store per-user `"sources"` replies in local JS `Map`s. Moving them to `SETEX sources:<channel>:<userId> 3600 <json>` prevents memory leaks and enables horizontal scaling across multiple bot pods.
4. **Configure Eviction Policy:** Set Redis `maxmemory` and `maxmemory-policy allkeys-lru` so cached claims never trigger OOM errors under viral spikes.

---

## 5. Every Individual Service Explained (How It Works & Why This Approach)

### 5.1 `VerificationController` — 4-Tier Resolution Funnel
- **How it works:** Orchestrates `DatasetService` -> `CacheService` -> `ClusterService` -> `LLMService + NewsService` -> MongoDB + Redis persistence -> `Verification` audit logging.
- **Why this approach:** Implements a **cost-and-latency funnel** where cheapest deterministic checks run first (`<5ms` Redis / MongoDB) and expensive generative/network checks (`1–5s`, 2 LLM calls + 6 HTTP APIs) run only as a last resort.

### 5.2 `DatasetService` & `importDataset.js` — Grounded Fact-Check Corpus
- **How it works:** Loads `factcheck_dataset.xlsx` (`26,232` rows across `19` organizations and `9` Indian languages) into `FactCheckRecord` via 100-row `bulkWrite` upserts, assigning publisher trust scores (`75–100`). `DatasetService` searches via MongoDB `$text` index (`trustScore >= 75`).
- **Why this approach:** Anchors verdicts in human-verified IFCN/PIB journalism with real source URLs. Using `bulkWrite` batches keeps ETL fast and idempotent via `originalId`.

### 5.3 `hashGenerator.js` — Deterministic Claim Fingerprinting
- **How it works:** Lowercases text -> removes punctuation -> collapses whitespace -> trims -> SHA-256 hex truncated to `16` characters (`64` bits).
- **Why this approach:** Collapses formatting noise (`"MODI PM!!"`, `"modi   pm"`) to the exact same Redis key without extra network calls. Truncating to 16 hex chars keeps Redis keys compact while remaining practically collision-free at this scale.

### 5.4 `ClusterService` & `Claim.js` — Paraphrase Reuse & Viral Velocity
- **How it works:** Extracts up to 5 non-stopword tokens (`length > 3`), runs a MongoDB `$and` case-insensitive `$regex` query on `Claim.extractedClaim`, reuses the stored verdict, warms Redis for the new hash, and tracks `velocityScore` (incremented when re-queried within 10 minutes). `Claim` auto-expires after 7 days via MongoDB TTL.
- **Why this approach:** Catches slightly rephrased viral forwards without deploying/maintaining a vector database or embedding pipeline. The 7-day TTL prevents stale breaking-news verdicts from cluttering the DB.

### 5.5 `LLMService` — Two-Stage Extraction & 3-Category Reasoning
- **How it works:** Uses Groq `llama-3.3-70b-versatile` (with OpenAI & `mock` fallbacks). Stage 1 (`extractClaim`, `max_tokens: 50`) distills noisy forwards into a 5–10 word search query. Stage 2 (`verifyClaim`, `max_tokens: 800`, `temp: 0.2`) classifies into `General Fact`, `Dynamic News`, or `Opinion` and outputs strict JSON in English + Hindi.
- **Why this approach:**
  - Two-stage prompting prevents conversational noise from ruining news search queries.
  - 3-way classification prevents well-known static facts (e.g., capitals, current PM) from being falsely marked `UNVERIFIED` when breaking-news APIs return nothing, and keeps subjective opinions un-fact-checked (`OPINION`).
  - Generating Hindi inline eliminates a separate translation API hop.

### 5.6 `NewsService` — 6-Source Parallel OSINT Aggregator & 70/30 Fusion
- **How it works:** Queries DuckDuckGo Instant Answers, Wikipedia, GDELT 2.0, NewsAPI.org, DuckDuckGo `site:` (8 priority Indian/global domains), and Google Fact Check Tools concurrently via `Promise.allSettled` (`6000 ms` timeout). Sorts by domain tier (`high`/`medium`/`low`), deduplicates, caps at 8 articles, computes `credibilityScore`, and `VerificationController` fuses `Math.round(llmConfidence * 0.7 + newsCredibility * 0.3)` for `Dynamic News`.
- **Why this approach:** `Promise.allSettled` guarantees resilience if individual third-party APIs rate-limit or fail. Multi-source aggregation cross-checks Indian government portals (`pib.gov.in`), global wires (`reuters.com`, `apnews.com`), and fact-checkers (`Google Fact Check`) simultaneously.

### 5.7 Multi-Channel Gateways (`wtsp.js`, `webhookController.js`, `telegram-bot.js`, Chrome Extension)
- **How it works:**
  - `wtsp.js` (`:5001`) & `telegram-bot.js` (`:8050`) run as standalone edge services talking to `server.js` (`:5000`) over HTTP, while `webhookController.js` provides an in-process alternative inside `server.js`.
  - Chrome Extension (`satyabot-extension/`) uses `popup.js` (manual verification), `background.js` (right-click context menu + notifications), and `content.js` (`MutationObserver` scanning Twitter, Facebook, WhatsApp Web forwards, and news headlines).
- **Why this approach:** Decoupling bot gateways isolates Telegram polling loops and Twilio XML parsing from core verification logic, while the Chrome extension brings verification directly into users' browsing and WhatsApp Web feeds.

---

## 6. Code-Level Implementation Questions ("How Is This Done?")

**Q1: How does `webhookController.js` invoke `VerificationController` in-process without HTTP overhead?**
- It builds a synthetic `verificationRequest = { body: { text, userId, location: null } }` and a `mockRes` object (`{ status: () => ({ json: (data) => { verificationResult = data; } }) }`), then awaits `verificationController.verifyWithDataset(verificationRequest, mockRes, next)`.

**Q2: Why does `FactCheckRecord.js` configure `{ language_override: 'text_language' }` on its `$text` index?**
- MongoDB's `$text` index reserves a document field named `language` to choose a stemmer. Because our dataset's `language` field holds unsupported stemmer values like `"Tamil"`, `"Hindi"`, `"Bangla"`, and `"Odia"`, leaving the default would throw MongoDB index errors on insert. Redirecting `language_override` to an unused field (`text_language`) lets MongoDB index all 9 languages without error.

**Q3: How does `wtsp.js` avoid Twilio's 1,600-char message limit without cutting words mid-sentence?**
- `sendTwiML()` checks `MAX_LEN = 1500`. For longer reports, `splitMessage()` searches backward for `\n\n` (paragraph breaks), then `\n` (line breaks), only hard-cutting at `1500` if no break appears past 30% of the chunk. Every chunk is XML-escaped (`escapeXml`) into separate `<Message>` elements inside `<Response>`.

**Q4: How does `content.js` prevent its `MutationObserver` from looping infinitely when injecting verdict badges?**
- Every DOM scanner checks `element.hasAttribute('data-satyabot-checked')` and marks `element.setAttribute('data-satyabot-checked', 'true')` before calling the API, so DOM mutations caused by `addVerificationBadge()` never re-trigger verification on the same post.

**Q5: How does `llmService.js` handle LLMs returning markdown fences or conversational text around JSON?**
- It strips ` ```json ` and ` ``` ` wrappers, extracts the first `{[\s\S]*}` block via regex, validates `status` and `confidence_score`, and falls back to a safe bilingual `UNVERIFIED` JSON object on any parse/network error.

**Q6: Why does `verifyWithDataset()` still call `llmService` and `newsService` even after finding a dataset match?**
- Historical dataset rows store terse headlines and labels rather than user-friendly explanations. `verifyWithDataset()` wraps `extractClaim` -> `fetchRelatedNews` -> `verifyClaim` in a non-blocking `try/catch` to generate rich English + Hindi explanations and fresh news links, while falling back to deterministic templates if enrichment fails.

---

## 7. Optimization & Scaling Questions ("How Would You Optimize / Scale This?")

| Area | Current Bottleneck in Code | Production Optimization |
| :--- | :--- | :--- |
| **1. Paraphrase Clustering** | `clusterService.js` runs `$and` case-insensitive `$regex` queries on `Claim.extractedClaim` (slow scan, misses synonyms & Hindi-to-English matches). | Generate multilingual dense embeddings (e.g., `bge-m3` / `text-embedding-3-small`) and use **MongoDB Atlas Vector Search** or **Qdrant/pgvector** (`cosine >= 0.88`). |
| **2. Redis Trending** | `cacheService.getTrending()` runs `KEYS trending:*` ($O(N)$ blocking scan) + $N$ sequential `GET`s. | Use a Redis **Sorted Set** (`ZINCRBY` + `ZREVRANGE ... WITHSCORES`) with 10-min time buckets, and wrap `INCR`+`EXPIRE` atomically in a Lua script/`MULTI`. |
| **3. OCR Throughput** | `localOcrService.js` initializes only **1** `Tesseract` worker (unused `workerPool` config) and runs inside the API process (`maxQueueSize: 10`). | Use `Tesseract.createScheduler()` with a pool of workers (`os.cpus().length`), or offload OCR jobs to dedicated worker containers via **BullMQ + Redis**. |
| **4. Twilio 15s Timeout** | `wtsp.js` and `webhookController.js` run OCR + 6 news APIs + 2 LLM calls synchronously inside `POST /webhook`. Cold runs risk Twilio's ~15s timeout. | Return `200 OK` immediately (empty `<Response/>` or `"Analyzing..."`), process asynchronously in a worker queue, and push the result via Twilio's REST Messages API. |
| **5. Extension Rate-Limit Burn** | `content.js` calls `POST /api/verify` per visible DOM element on every unthrottled `MutationObserver` event against a `100 req/min/IP` limit. | Debounce `MutationObserver` (500 ms), gate with `IntersectionObserver`, cache hashes in `chrome.storage.local`, and expose `POST /api/verify/batch` (referencing `LIMITS.MAX_BATCH_SIZE: 10` in `constants.js`). |
| **6. Stateful In-Memory Caches** | `userSourcesCache` is a process-local `Map` in `wtsp.js`, `webhookController.js`, and `telegram-bot.js` (unbounded memory growth, breaks multi-instance scaling). | Persist `sources:{channel}:{userId}` in Redis with `SETEX` (1-hour TTL). |
| **7. Multilingual Keyword Search** | `newsService._extractSearchKeywords()` uses `replace(/[^\w\s]/g, '')`, which strips Devanagari/Hindi characters because `\w` is ASCII-only! | Use Unicode regex `[^\p{L}\p{N}\s]` (`u` flag) and/or translate non-English claims via `translator.js` before querying English-centric NewsAPI/GDELT endpoints. |
| **8. Security & Config Drift** | `/api/admin/*` routes are unprotected despite `ADMIN_SECRET_KEY` in `.env`; webhooks lack signature checks; `LLM_MAX_TOKENS=500` in `.env` is ignored by `constants.js` (`800`); `redis.js` uses top-level `host`/`port` on `node-redis` v4; Jest has 0 tests. | Add `x-admin-key` middleware, validate `X-Twilio-Signature` & `X-Telegram-Bot-Api-Secret-Token`, move Redis `host`/`port` into `socket: {}`, wire `process.env` overrides cleanly, and add Jest + Supertest suites with mocked Groq/Redis/Axios. |

---

## 8. Failure Modes, Security & Behavioral Questions

**Q1: What happens if Groq API goes down or rate-limits (`429`)?**
- `extractClaim()` falls back to `userText.substring(0, 100)`. `verifyClaim()` catches the error and returns a structured `UNVERIFIED` bilingual response (`confidence_score: 0`) so the user never sees a raw 500 error. Next optimization: circuit-breaker fallback to OpenAI/Gemini.

**Q2: What happens if a single news API (e.g., NewsAPI quota exhausted or GDELT timeout) fails?**
- `newsService.fetchRelatedNews()` uses `Promise.allSettled` with a `6000 ms` timeout per fetcher. Failed/rejected promises are logged as warnings and ignored; whatever sources succeeded (e.g., Wikipedia, DuckDuckGo, Google Fact Check) are still ranked and passed to the LLM.

**Q3: How does `NewsService._calculateCredibilityScore` work, and what is its weakness?**
- Currently, if any Wikipedia or `high`-tier news result is returned, it immediately returns `100` (`newsService.js:L406-L411`); otherwise it computes a weighted tier ratio (`max 60`) plus diversity bonuses (`+7` to `+12` per API source).
- *Candid critique:* Returning `100` on a single Wikipedia match can over-inflate `credibilityScore` for a fake breaking-news claim merely mentioning a famous entity (like `"India"` or `"RBI"`). A stronger design weights source **relevance + publication recency + stance agreement**.

**Q4: How does MongoDB avoid unbounded storage growth?**
- Ephemeral `claims` expire automatically after **7 days** (`604,800s` TTL index), `verifications` audit logs expire after **30 days** (`2,592,000s` TTL index), while `factcheckrecords` remain permanent reference data.

**Q5: How do you handle `adminController.getStats()` performance metrics?**
- `getStats()` queries `Claim` and `Verification` counts in parallel via `Promise.all` and computes `avgProcessingTimeMs` and `cacheHitRate` over the **last 5** `Verification` records (`limit(5)`). *Optimization:* At scale, replace `limit(5)` with a MongoDB `$match` + `$group` aggregation over the last 24 hours (or pre-aggregated Redis metrics) for statistically meaningful telemetry.

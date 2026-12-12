# SatyaBot — AI-Powered Multi-Channel Fact-Checking Platform

**SatyaBot** is a modular, multi-channel misinformation verification system built for the Indian digital ecosystem. It verifies text claims and image screenshots (English and Hindi) across **WhatsApp**, **Telegram**, and a **Chrome Browser Extension (Manifest V3)** by orchestrating a **4-tier verification funnel**:

1. **Historical Fact-Check Dataset (`26,232` records)** via MongoDB full-text search
2. **Exact-Match Claim Cache** via normalized 16-char SHA-256 hashes in Redis
3. **Near-Duplicate Claim Clustering** via keyword `$and` regex matching in MongoDB
4. **Live RAG-Style Verification** combining **local bilingual OCR** (`Sharp` + `Tesseract`), **6 concurrent OSINT/News APIs**, and **LLM reasoning** (`Groq LLaMA-3.3 70B` / `OpenAI`) with **70/30 confidence score fusion**.

> Looking for interview preparation, design rationales ("why this approach?"), and scaling/optimization answers? See **[INTERVIEW_GUIDE.md](./INTERVIEW_GUIDE.md)**.

---

## Table of Contents

- [1. High-Level System Architecture](#1-high-level-system-architecture)
- [2. Internal Module Wiring & Connections](#2-internal-module-wiring--connections)
- [3. End-to-End Request Flows (All 4 Flows)](#3-end-to-end-request-flows-all-4-flows)
  - [3.1 Chrome Extension Flow (`POST /api/verify`)](#31-chrome-extension-flow-post-apiverify)
  - [3.2 WhatsApp Bot Flow (`wtsp.js` / `webhookController.js`)](#32-whatsapp-bot-flow-wtspjs--webhookcontrollerjs)
  - [3.3 Telegram Bot Flow (`telegram-bot.js`)](#33-telegram-bot-flow-telegram-botjs)
  - [3.4 Offline Dataset ETL & Cache Seeding Flow](#34-offline-dataset-etl--cache-seeding-flow)
- [4. Every File & Component Explained](#4-every-file--component-explained)
  - [4.1 Entry Points & Middleware](#41-entry-points--middleware)
  - [4.2 Controllers](#42-controllers)
  - [4.3 Core Services](#43-core-services)
  - [4.4 Utilities, Config & Models](#44-utilities-config--models)
  - [4.5 Channel Clients (Extension, WhatsApp, Telegram)](#45-channel-clients-extension-whatsapp-telegram)
  - [4.6 Scripts, Auxiliary & Draft Files](#46-scripts-auxiliary--draft-files)
- [5. Environment Configuration (`.env` Reference)](#5-environment-configuration-env-reference)
- [6. Database & Cache Schema Reference](#6-database--cache-schema-reference)
- [7. Complete REST API Reference (17 Endpoints)](#7-complete-rest-api-reference-17-endpoints)
- [8. Local Setup & Running Everything](#8-local-setup--running-everything)

---

## 1. High-Level System Architecture

SatyaBot runs as **3 Node.js processes** plus **1 Chrome Extension**, backed by **MongoDB**, **Redis**, and external LLM/News/Messaging APIs.

```mermaid
flowchart TB
    subgraph Channels["1. User Touchpoints"]
        EXT["Chrome Extension (MV3)<br/>popup.js | background.js | content.js"]
        WA["WhatsApp User<br/>(via Twilio Sandbox)"]
        TG["Telegram User<br/>(Text & Screenshots)"]
    end

    subgraph Gateways["2. Channel Gateways (Optional Standalone Microservices)"]
        WTSP["WhatsApp Gateway — wtsp.js (:5001)<br/>• Pre-filters greetings & 'sources'<br/>• Downloads Twilio Media (Basic Auth)<br/>• Formats 1500-char TwiML XML chunks"]
        TGBOT["Telegram Gateway — telegram-bot.js (:8050)<br/>• node-telegram-bot-api (Long Polling)<br/>• Pre-filters greetings, /stats, 'sources'<br/>• Formats Markdown reports"]
    end

    subgraph Core["3. Main Verification Backend — server.js (:5000)"]
        direction TB
        MW["Middleware Stack<br/>helmet() -> cors() -> express.json(10MB) -> rateLimiter (100/min/IP)"]
        
        subgraph Controllers["Controllers & Routers"]
            VER_C["VerificationController<br/>/api/verify & /api/verify/dataset"]
            OCR_R["OCR Router (/api/ocr)<br/>Multer (10MB memory) -> LocalOcrService"]
            WH_C["WebhookController<br/>In-process /webhook, /api/webhook/*"]
            ADM_C["AdminController<br/>/api/admin/trending, stats, clusters, heatmap"]
        end

        subgraph Services["Core Business Services"]
            DS["DatasetService<br/>MongoDB $text index search"]
            CACHE["CacheService<br/>SHA-256 Redis get/set + trending"]
            CLUST["ClusterService<br/>Keyword $and regex matching"]
            LLM["LLMService<br/>extractClaim + verifyClaim"]
            NEWS["NewsService<br/>6 parallel fetchers + tier scorer"]
            OCR["LocalOcrService<br/>Sharp + Tesseract (eng+hin)"]
        end
    end

    subgraph Data["4. Persistence Layer"]
        REDIS[("Redis<br/>claim:{hash} (TTL 1h / 24h)<br/>trending:{hash} (TTL 10m)")]
        MONGO[("MongoDB<br/>factcheckrecords (26,232 docs)<br/>claims (7-day TTL)<br/>verifications (30-day TTL)")]
    end

    subgraph External["5. External APIs"]
        GROQ["Groq API (llama-3.3-70b-versatile)<br/>or OpenAI Chat Completions"]
        OSINT["DuckDuckGo | Wikipedia | GDELT 2.0<br/>NewsAPI.org | Google Fact Check Tools"]
        TWILIO["Twilio Media & Messaging"]
        TGAPI["Telegram Bot API"]
    end

    EXT -->|"POST /api/verify"| MW
    WA -->|"POST /webhook"| WTSP
    WA -.->|"Alt direct webhook:<br/>POST /webhook or /api/webhook/whatsapp"| MW
    TG <-->|"Long Polling"| TGBOT
    TG -.->|"Alt webhook:<br/>POST /api/webhook/telegram"| MW

    WTSP -->|"HTTP POST /api/ocr/extract<br/>HTTP POST /api/verify/dataset"| MW
    TGBOT -->|"HTTP POST /api/ocr/extract<br/>HTTP POST /api/verify/dataset"| MW
    WTSP <-->|"GET MediaUrl0"| TWILIO
    TGBOT <-->|"getFileLink + sendMessage"| TGAPI

    MW --> VER_C & OCR_R & WH_C & ADM_C
    WH_C -.->|"In-process call (mockRes)"| VER_C
    WH_C --> OCR

    OCR_R --> OCR
    VER_C --> DS & CACHE & CLUST & LLM & NEWS
    ADM_C --> CACHE & MONGO

    DS <--> MONGO
    CLUST <--> MONGO
    CACHE <--> REDIS
    LLM <--> GROQ
    NEWS <--> OSINT
```

### Key Architectural Insight: Dual Integration Mode for Bots
Notice that WhatsApp and Telegram each have **two deployment paths** in this codebase:
- **Decoupled Microservice Mode (Active Dev Setup):** `wtsp.js` (`:5001`) and `telegram-bot.js` (`:8050`) run as separate processes communicating with `server.js` (`:5000`) over HTTP (`BACKEND_API_URL`). This isolates bot crashes/polling loops from the core verification API.
- **Monolithic In-Process Webhook Mode:** `server.js` also mounts `webhookController.js` at `/webhook` and `/api/webhook/{whatsapp,telegram}`, calling `localOcrService` and `verificationController.verifyWithDataset` directly in-process using a lightweight `mockRes` object—eliminating the extra HTTP hop.

---

## 2. Internal Module Wiring & Connections

How files inside `satyabot-backend/` import and depend on each other:

```mermaid
flowchart LR
    SERVER["server.js"] --> DB["config/database.js"]
    SERVER --> REDIS_CFG["config/redis.js"]
    SERVER --> OCR_SVC["services/localOcrService.js"]
    SERVER --> ERR["middleware/errorHandler.js"]
    SERVER --> R_VER["routes/verification.routes.js"]
    SERVER --> R_OCR["routes/ocr.routes.js"]
    SERVER --> R_WH["routes/webhook.routes.js"]
    SERVER --> R_ADM["routes/admin.routes.js"]

    R_VER --> RL["middleware/rateLimiter.js"]
    R_VER --> C_VER["controllers/verificationController.js"]
    R_OCR --> OCR_SVC
    R_WH --> C_WH["controllers/webhookController.js"]
    R_ADM --> C_ADM["controllers/adminController.js"]

    C_WH --> C_VER
    C_WH --> OCR_SVC

    C_VER --> DS_SVC["services/datasetService.js"]
    C_VER --> CACHE_SVC["services/cacheService.js"]
    C_VER --> CLUST_SVC["services/clusterService.js"]
    C_VER --> LLM_SVC["services/llmService.js"]
    C_VER --> NEWS_SVC["services/newsService.js"]
    C_VER --> HASH["utils/hashGenerator.js"]
    C_VER --> M_CLAIM["models/Claim.js"]
    C_VER --> M_VER["models/Verification.js"]

    C_ADM --> CACHE_SVC
    C_ADM --> M_CLAIM
    C_ADM --> M_VER

    DS_SVC --> M_FC["models/FactCheckRecord.js"]
    CLUST_SVC --> M_CLAIM
    CACHE_SVC --> REDIS_CFG
    CACHE_SVC --> CONST["config/constants.js"]
    LLM_SVC --> CONST
    NEWS_SVC --> CONST
```

---

## 3. End-to-End Request Flows (All 4 Flows)

### 3.1 Chrome Extension Flow (`POST /api/verify`)

Used by [popup.js](file:///D:/Finals/vit/satyabot-extension/popup/popup.js), [background.js](file:///D:/Finals/vit/satyabot-extension/background.js), and [content.js](file:///D:/Finals/vit/satyabot-extension/content/content.js) via [api.js](file:///D:/Finals/vit/satyabot-extension/utils/api.js).

```mermaid
sequenceDiagram
    autonumber
    participant Ext as Chrome Extension (Popup / Content / ContextMenu)
    participant RL as RateLimiter (100 req/min/IP)
    participant VC as VerificationController.verify()
    participant Hash as hashGenerator
    participant Redis as CacheService (Redis)
    participant Clust as ClusterService (MongoDB Claim)
    participant LLM as LLMService (Groq)
    participant News as NewsService (6 APIs)

    Ext->>RL: POST /api/verify { text, userId, location }
    RL->>VC: Allowed -> forward request
    VC->>Hash: generateHash(text) -> normalize & SHA-256[:16]
    VC->>Redis: get("claim:{claimHash}")

    alt Redis HIT
        Redis-->>VC: Cached JSON result
        VC->>Redis: incrementTrending("trending:{claimHash}", 600s)
        VC->>VC: _logVerification(cacheHit: true)
        VC-->>Ext: 200 { ...cached, cached: true }
    else Redis MISS
        VC->>Clust: findSimilarClaim(text) ($and regex on top 5 keywords)
        alt Cluster HIT
            Clust-->>VC: Existing Claim doc
            VC->>Clust: similarClaim.incrementQuery() (+1 velocityScore if <10m)
            VC->>Redis: set("claim:{claimHash}", result, 3600s)
            VC-->>Ext: 200 { ...result, clustered: true }
        else Cluster MISS (Full Live Pipeline)
            VC->>LLM: extractClaim(text) [max_tokens: 50]
            LLM-->>VC: 5-10 word extractedClaim
            VC->>News: fetchRelatedNews(extractedClaim) [Promise.allSettled, 6s]
            News-->>VC: { sources[<=8], credibilityScore, articles }
            VC->>LLM: verifyClaim(extractedClaim, articles) [max_tokens: 800]
            LLM-->>VC: { classification, status, confidence_score, EN/HI, action }
            VC->>VC: Fuse score (General Fact=LLM | Opinion=0 | Dynamic News=0.7*LLM + 0.3*News)
            VC->>Clust: Claim.findOneAndUpdate(upsert, 7-day TTL)
            VC->>Redis: set("claim:{claimHash}", finalResult) + incrementTrending
            VC->>VC: _logVerification(llmCalls: 2, newsApiCalls)
            VC-->>Ext: 200 { ...finalResult, cached: false }
        end
    end
```

---

### 3.2 WhatsApp Bot Flow (`wtsp.js` / `webhookController.js`)

```mermaid
flowchart TD
    A["Twilio sends POST /webhook<br/>(Body, From, NumMedia, MediaUrl0, MediaContentType0)"] --> B{"Greeting or empty?<br/>(hi, hello, namaste, help)"}
    B -- Yes --> B1["Return Welcome / Help TwiML immediately<br/>(0 LLM / DB calls)"]
    B -- No --> C{"Body === 'sources'?"}
    C -- Yes --> C1["Read userSourcesCache.get(From)<br/>Return numbered source links in TwiML"]
    C -- No --> D{"NumMedia > 0 AND<br/>image/*?"}

    D -- Yes --> E["downloadTwilioMedia(MediaUrl0)<br/>Basic Auth (SID + Token), 20s timeout, <=10MB"]
    E --> F["POST /api/ocr/extract<br/>Sharp preprocess + Tesseract (eng+hin)"]
    F --> G{"OCR success &<br/>len >= 10 &<br/>confidence >= threshold?"}
    G -- "No (wtsp: <50%, controller: <60%)" --> G1["Return Blurry / Low Confidence TwiML"]
    G -- Yes --> H["Combine caption + extracted OCR text"]

    D -- No --> I["Take Body text (sliced to 2000 chars in wtsp.js)"]
    H --> J["Call POST /api/verify/dataset"]
    I --> J

    J --> K{"FactCheckRecord $text match?<br/>(trustScore >= 75)"}
    K -- Yes --> L["Increment usage + run LLM/News enrichment<br/>(graceful fallback if enrichment fails)"]
    K -- No --> M["Run verify() funnel<br/>(Redis -> Cluster -> Live LLM+News)"]

    L --> N["Save sources in userSourcesCache.set(From)"]
    M --> N
    N --> O["Format plain-text report (EN + HI + IT Act alert if FAKE)<br/>Split at <=1500 chars on \\n\\n -> XML-escaped TwiML"]
```

---

### 3.3 Telegram Bot Flow (`telegram-bot.js`)

1. `telegram-bot.js` maintains an active **long-polling** connection to Telegram via `new TelegramBot(TELEGRAM_BOT_TOKEN, { polling: true })` and runs a `/health` Express server on port `8050`.
2. On `bot.on('message')`:
   - **Pre-filters:** Replies immediately to greetings (`/start`, `hi`, `namaste`, `नमस्ते`), `/stats` (returns in-memory counters + `averageProcessingTime`), or `sources` (looks up `userSourcesCache.get(userId)`).
   - **Image Handling:** Supports both compressed photos (`msg.photo`, choosing highest-resolution last element) and uncompressed image files (`msg.document` with `image/*` MIME). Downloads via `bot.getFileLink(file_id)`, posts multipart `FormData` to `POST /api/ocr/extract`, and gates at `length >= 10` and `confidence >= 40%`.
   - **Verification & Reply:** Sends `"typing"` chat action, posts to `POST /api/verify/dataset`, caches returned `sources` in `userSourcesCache`, updates rolling average latency, and sends a Telegram Markdown-formatted report.

---

### 3.4 Offline Dataset ETL & Cache Seeding Flow

```mermaid
flowchart LR
    XLSX["data/raw/factcheck_dataset.xlsx<br/>(11.46 MB, 26,232 rows)"] -->|"npm run import:dataset<br/>(importDataset.js)"| TRANSFORM["Transform Rows<br/>• Standardize labels (FAKE->FALSE, REAL->TRUE)<br/>• 16-char SHA-256 claimHash<br/>• Extract up to 10 keywords<br/>• Assign trustScore (75-100)"]
    TRANSFORM -->|"bulkWrite (100 rows/batch)"| FC[("MongoDB: factcheckrecords<br/>Full-Text Index on statement + statementEnglish")]
    FC -->|"npm run seed:cache<br/>(seedCache.js, trustScore>=80, limit 5000)"| CLAIMS[("MongoDB: claims")]
    FC -->|"seedCache.js"| REDIS[("Redis: claim:{hash}<br/>TTL = 24 hours (86,400s)")]
    FC -->|"npm run analyze:dataset<br/>(analyzeDataset.js)"| STATS["Console Analytics<br/>Labels, Sources, Regions, Languages"]
```

---

## 4. Every File & Component Explained

### 4.1 Entry Points & Middleware

| File | Responsibility | Key Implementation Details |
| :--- | :--- | :--- |
| [server.js](file:///D:/Finals/vit/satyabot-backend/server.js) | Main API Server (`:5000`) | Boots `connectDB()`, `connectRedis()`, and `localOcrService.initialize()` sequentially before `app.listen()`. Applies `helmet()`, `cors()`, `express.json({ limit: '10mb' })`, `express.urlencoded({ extended: true })`, request logger, mounts `/api/*` + `/webhook` + `/health`, and registers `SIGTERM`/`SIGINT` graceful OCR worker shutdown. |
| [rateLimiter.js](file:///D:/Finals/vit/satyabot-backend/src/middleware/rateLimiter.js) | IP Throttling | Uses `express-rate-limit` (`60,000 ms` window, `100` max requests/IP) on `/api/verify*`, returning HTTP `429` with `code: 'RATE_LIMIT_EXCEEDED'`. |
| [errorHandler.js](file:///D:/Finals/vit/satyabot-backend/src/middleware/errorHandler.js) | Global Error Handler | Maps Mongoose `ValidationError` -> `400`, Mongo duplicate key `11000` -> `409`, `JsonWebTokenError` -> `401`, and generic errors -> `500` (including stack trace only when `NODE_ENV === 'development'`). |

### 4.2 Controllers

| File | Responsibility | Key Implementation Details |
| :--- | :--- | :--- |
| [verificationController.js](file:///D:/Finals/vit/satyabot-backend/src/controllers/verificationController.js) | Verification Funnel Orchestrator | Exposes `verifyWithDataset()` (dataset-first + live enrichment + fallback to `verify()`) and `verify()` (Redis -> Cluster -> LLM+News -> Score Fusion -> DB upsert & Redis write-back). Logs every verification to `Verification` collection. |
| [webhookController.js](file:///D:/Finals/vit/satyabot-backend/src/controllers/webhookController.js) | In-Process Bot Handler | Handles `/webhook`, `/api/webhook/whatsapp`, and `/api/webhook/telegram`. Downloads Twilio/Telegram images, runs `localOcrService` in-process, calls `verificationController.verifyWithDataset` via a `mockRes` adapter, stores per-user sources in `this.userSourcesCache`, and formats TwiML (1500-char chunked) or Telegram Markdown. |
| [adminController.js](file:///D:/Finals/vit/satyabot-backend/src/controllers/adminController.js) | Analytics & Monitoring | Serves 4 read endpoints: `/trending` (cross-references Redis `trending:*` counts with MongoDB `Claim`), `/stats` (document counts + avg latency/cache-hit rate across the last 5 `Verification` logs), `/clusters` (groups `Claim` by `clusterGroup` where `count > 1`), and `/heatmap` (unwinds `Claim.regions` by status). |

### 4.3 Core Services

| File | Responsibility | Key Implementation Details |
| :--- | :--- | :--- |
| [datasetService.js](file:///D:/Finals/vit/satyabot-backend/src/services/datasetService.js) | Historical Fact-Check Lookup | Runs `FactCheckRecord.find({ $text: { $search }, trustScore: { $gte: 75 } })` sorted by `$meta: 'textScore'`, tracks `usedInVerification` count, and provides regional/aggregate dataset stats. |
| [cacheService.js](file:///D:/Finals/vit/satyabot-backend/src/services/cacheService.js) | Redis Caching & Velocity | Manages `claim:{hash}` JSON caching (`setEx` with `CACHE.TTL`) and `trending:{hash}` atomic counters (`incr` + `expire 600s`). Fails open on Redis errors so outages never break verification. |
| [clusterService.js](file:///D:/Finals/vit/satyabot-backend/src/services/clusterService.js) | Keyword Claim Clustering | Extracts up to 5 non-stopword tokens (`length > 3`), queries `Claim` with `$and` case-insensitive `$regex` to reuse verdicts for slightly reworded claims, and generates deterministic sorted `clusterGroup` IDs (`kw1_kw2_kw3`). |
| [llmService.js](file:///D:/Finals/vit/satyabot-backend/src/services/llmService.js) | AI Reasoning Engine | Supports `groq` (`groq-sdk`, default `llama-3.3-70b-versatile`), `openai` (Axios), and `mock` mode. Runs 2-stage inference: `extractClaim` (`max_tokens: 50`) and `verifyClaim` (`max_tokens: 800`, `temp: 0.2`) classifying claims into `General Fact`, `Dynamic News`, or `Opinion`, outputting strict bilingual JSON. |
| [newsService.js](file:///D:/Finals/vit/satyabot-backend/src/services/newsService.js) | 6-Source OSINT Aggregator | Extracts up to 6 search keywords and runs 6 concurrent HTTP fetchers via `Promise.allSettled` (`6000 ms` timeout): DuckDuckGo Instant Answer, Wikipedia Search+REST Summary, GDELT 2.0, NewsAPI.org, DuckDuckGo `site:` trusted search, and Google Fact Check Tools. Sorts by domain tier (`high`/`medium`/`low`), deduplicates, caps at 8 results, and computes a `0–100` `credibilityScore`. |
| [localOcrService.js](file:///D:/Finals/vit/satyabot-backend/src/services/localOcrService.js) | Local Bilingual OCR | Uses `sharp` (`greyscale`, `normalize`, `sharpen`, `<=2000px` resize) + a `Tesseract.js` worker (`eng+hin` traineddata). Strips non-ASCII/non-Devanagari noise, enforces `maxQueueSize = 10` backpressure, and rejects `<10` chars & `<50%` confidence. |

### 4.4 Utilities, Config & Models

| File | Responsibility |
| :--- | :--- |
| [constants.js](file:///D:/Finals/vit/satyabot-backend/src/config/constants.js) | Centralizes status enums (`FAKE`, `TRUE`, `UNVERIFIED`), Redis prefixes/TTLs, `TRUSTED_SOURCES` (35 international & Indian domains), LLM defaults (`MAX_TOKENS: 800`, `TEMPERATURE: 0.2`, `TIMEOUT: 15000`), and payload limits. |
| [database.js](file:///D:/Finals/vit/satyabot-backend/src/config/database.js) | Connects Mongoose (`maxPoolSize: 10`, `serverSelectionTimeoutMS: 5000`, `socketTimeoutMS: 45000`) and logs disconnect/error events. |
| [redis.js](file:///D:/Finals/vit/satyabot-backend/src/config/redis.js) | Initializes `node-redis` v4 client with exponential-like reconnect strategy (`retries * 500 ms`, max 10 retries). |
| [hashGenerator.js](file:///D:/Finals/vit/satyabot-backend/src/utils/hashGenerator.js) | Deterministic normalizer: lowercase -> strip punctuation -> collapse whitespace -> trim -> SHA-256 hex truncated to 16 chars. |
| [logger.js](file:///D:/Finals/vit/satyabot-backend/src/utils/logger.js) | Winston structured logger writing colorized logs to Console, errors to `logs/error.log`, and all logs to `logs/combined.log`. |
| [translator.js](file:///D:/Finals/vit/satyabot-backend/src/utils/translator.js) | Wrapper around `translatte` (`en` -> `hi`) with fallback to original text. *(In active flows, `llmService.js` generates Hindi directly in the LLM JSON output to avoid extra latency.)* |
| [Claim.js](file:///D:/Finals/vit/satyabot-backend/src/models/Claim.js), [FactCheckRecord.js](file:///D:/Finals/vit/satyabot-backend/src/models/FactCheckRecord.js), [Verification.js](file:///D:/Finals/vit/satyabot-backend/src/models/Verification.js) | Mongoose schemas for cached/clustered claims (7-day TTL), imported fact-check corpus (`$text` index), and audit logs (30-day TTL). |

### 4.5 Channel Clients (Extension, WhatsApp, Telegram)

| File | Responsibility |
| :--- | :--- |
| [wtsp.js](file:///D:/Finals/vit/satyabot-backend/wtsp.js) | Standalone Express server (`:5001`) for Twilio WhatsApp webhooks (`/webhook`, `/health`, `/stats`). Handles greetings, `sources` follow-ups, Twilio media downloads, HTTP calls to Main API (`/ocr/extract` + `/verify/dataset`), and 1,500-char TwiML XML chunking. |
| [telegram-bot.js](file:///D:/Finals/vit/satyabot-telegram/telegram-bot.js) | Standalone Telegram long-polling bot + Express `/health` (`:8050`). Handles text, photos, image documents, `/stats`, greetings, `sources` follow-ups, and Markdown formatting. |
| [manifest.json](file:///D:/Finals/vit/satyabot-extension/manifest.json) | Chrome MV3 manifest declaring `contextMenus`, `notifications`, and `http://localhost:5000/*` host permission. |
| [api.js](file:///D:/Finals/vit/satyabot-extension/utils/api.js) | Browser `fetch()` wrapper with `AbortController` (`30s` timeout) calling `POST /api/verify` and `GET /api/admin/trending`. |
| [background.js](file:///D:/Finals/vit/satyabot-extension/background.js) | MV3 service worker registering right-click `"Verify claim with SatyaBot"` context menu and showing `chrome.notifications`. |
| [content.js](file:///D:/Finals/vit/satyabot-extension/content/content.js) & [content.css](file:///D:/Finals/vit/satyabot-extension/content/content.css) | DOM scanner with `MutationObserver` for Twitter/X, Facebook, WhatsApp Web (forwarded messages), and news headlines; injects inline badges and warning banners. |
| [popup.html](file:///D:/Finals/vit/satyabot-extension/popup/popup.html), [popup.js](file:///D:/Finals/vit/satyabot-extension/popup/popup.js), [popup.css](file:///D:/Finals/vit/satyabot-extension/popup/popup.css) | Dark glassmorphic popup UI with manual claim textarea, animated confidence counter, EN/HI tabs, suggested action box, and tier-badged source cards. |

### 4.6 Scripts, Auxiliary & Draft Files

| File | Purpose |
| :--- | :--- |
| [importDataset.js](file:///D:/Finals/vit/satyabot-backend/src/scripts/importDataset.js), [seedCache.js](file:///D:/Finals/vit/satyabot-backend/src/scripts/seedCache.js), [analyzeDataset.js](file:///D:/Finals/vit/satyabot-backend/src/scripts/analyzeDataset.js) | CLI ETL scripts (`npm run import:dataset`, `seed:cache`, `analyze:dataset`) for loading `factcheck_dataset.xlsx`, warming Redis, and printing corpus analytics. |
| [run.sh](file:///D:/Finals/vit/satyabot-backend/run.sh) | Convenience bash script running `npm install` -> `import:dataset` -> `analyze:dataset` -> `npm start`. |
| [test_fmt.js](file:///D:/Finals/vit/satyabot-backend/test_fmt.js), [test_webhook.js](file:///D:/Finals/vit/satyabot-backend/test_webhook.js) | Manual smoke scripts for testing WhatsApp/Telegram message formatting and posting a sample Telegram update to `/api/webhook/telegram`. |
| [llmService.backup.js](file:///D:/Finals/vit/satyabot-backend/src/services/llmService.backup.js) | Legacy Axios-based OpenAI/Groq LLM implementation kept as backup before migrating to `groq-sdk`. |
| [riskAssessmentService.js.save](file:///D:/Finals/vit/satyabot-backend/src/services/riskAssessmentService.js.save) | Saved draft of a keyword/viral-phrase pre-filter heuristic (0–100 risk scoring) not currently wired into the active pipeline. |
| [trainingService.js](file:///D:/Finals/vit/satyabot-backend/src/services/trainingService.js) | Empty (`0` bytes) placeholder reserved for future model training/fine-tuning logic. |
| [.script-cleaner/](file:///D:/Finals/vit/.script-cleaner/clean.js) | Helper utility (`clean.js` / `clean.py`) used during repo cleanup to strip JS comments and emojis. |
| [bot.md](file:///D:/Finals/vit/bot.md) & [document.txt](file:///D:/Finals/vit/document.txt) | Early Gemini WhatsApp webhook prompt spec (`bot.md`) and quick run instructions (`document.txt`). |

---

## 5. Environment Configuration (`.env` Reference)

> **Security Note:** Live API keys and tokens are redacted. Use placeholders in your local `.env` files.

### Backend (`satyabot-backend/.env` & `.env.example`)

| Variable | Example / Default | Consumer | Notes |
| :--- | :--- | :--- | :--- |
| `PORT` | `5000` | `server.js` | Main Express API port. |
| `WHATSAPP_SERVER_PORT` | `5001` | `wtsp.js` | Standalone WhatsApp webhook server port. |
| `BACKEND_API_URL` | `http://localhost:5000/api` | `wtsp.js` | Base URL called by `wtsp.js` for OCR & verification. |
| `NODE_ENV` | `development` | `server.js`, `errorHandler.js` | Enables stack traces in error responses when `development`. |
| `MONGODB_URI` | `mongodb://localhost:27017/satyabot` | `database.js` | Primary MongoDB URI. |
| `MONGODB_TEST_URI` | `mongodb://localhost:27017/satyabot_test` | `.env` | Reserved URI for Jest test runs. |
| `REDIS_HOST` / `REDIS_PORT` / `REDIS_PASSWORD` | `localhost` / `6379` / *(empty)* | `redis.js` | Redis connection details. |
| `CACHE_TTL` | `3600` | `constants.js`, `seedCache.js` | Default Redis claim TTL (`3600s`); `seedCache.js` uses `CACHE.TTL * 24`. |
| `LLM_PROVIDER` | `groq` *(or `openai`)* | `llmService.js` | Falls back to `mock` if selected provider's key is missing. |
| `GROQ_API_KEY` | `<your_groq_api_key>` | `llmService.js` | Groq SDK API key. |
| `OPENAI_API_KEY` | `<your_openai_api_key>` | `llmService.js` | Used when `LLM_PROVIDER=openai`. |
| `LLM_MODEL` | `llama-3.3-70b-versatile` | `llmService.js` | Chat completion model ID. |
| `LLM_MAX_TOKENS` / `LLM_TIMEOUT` | `500` / `15000` | `.env` | Declared in `.env`; `llmService.js` currently reads `800` / `15000` from `constants.js`. |
| `NEWS_API_KEY` | `<your_newsapi_key>` | `newsService.js` | NewsAPI.org key (fetcher skips if empty). |
| `GDELT_API_ENDPOINT` | `https://api.gdeltproject.org/api/v2/doc/doc` | `newsService.js` | GDELT 2.0 Document API endpoint. |
| `GOOGLE_NEWS_API` | `https://newsapi.org/v2/everything` | `newsService.js` | NewsAPI endpoint. |
| `GOOGLE_FACTCHECK_API_KEY` / `GEMINI_API_KEY` | `<your_google_api_key>` | `newsService.js` | `newsService.js` uses `GOOGLE_FACTCHECK_API_KEY` and falls back to `GEMINI_API_KEY`. |
| `TWILIO_ACCOUNT_SID` / `TWILIO_AUTH_TOKEN` | `<your_twilio_creds>` | `wtsp.js`, `webhookController.js` | Basic Auth credentials for downloading Twilio media URLs. |
| `WHATSAPP_NUMBER` | `<your_whatsapp_number>` | `.env` | Configured Twilio WhatsApp sender number. |
| `RATE_LIMIT_WINDOW_MS` / `RATE_LIMIT_MAX_REQUESTS` | `60000` / `100` | `rateLimiter.js` | 100 requests per 60s per IP on `/api/verify*`. |
| `ADMIN_SECRET_KEY` | `<your_admin_secret>` | `.env` | Reserved for admin auth (not yet enforced by middleware). |
| `OCR_MAX_QUEUE_SIZE` / `OCR_LANGUAGES` | `10` / `eng+hin` | `.env` | Declared in `.env`; `localOcrService.js` currently initializes `10` and `'eng+hin'`. |
| `LOG_LEVEL` | `info` | `logger.js` | Optional Winston log level. |
| `TELEGRAM_BOT_TOKEN` | `<your_telegram_token>` | `webhookController.js` | Optional if using Main Backend `/api/webhook/telegram`. |

### Telegram Service (`satyabot-telegram/.env`)

| Variable | Example / Default | Consumer | Notes |
| :--- | :--- | :--- | :--- |
| `TELEGRAM_BOT_TOKEN` | `<your_telegram_token>` | `telegram-bot.js` | Telegram BotFather token for long polling. |
| `BACKEND_API_URL` | `http://localhost:5000/api` | `telegram-bot.js` | Main Backend API base URL. |
| `PORT` | `8050` *(code default)* | `telegram-bot.js` | Health-check Express port. |
| `GEMINI_API_KEY` | *(commented out)* | — | Legacy comment from earlier prototype. |

---

## 6. Database & Cache Schema Reference

### MongoDB Collections

| Collection | Schema File | Key Indexes & TTLs |
| :--- | :--- | :--- |
| `claims` | `Claim.js` | Unique `claimHash`; `clusterGroup`; compound `{ velocityScore: -1, updatedAt: -1 }`; **TTL 7 days (`604,800s`)** on `createdAt`. |
| `factcheckrecords` | `FactCheckRecord.js` | Unique `originalId`; **Full-Text Index** `{ statement: 'text', statementEnglish: 'text' }` (`language_override: 'text_language'`); `{ label: 1, region: 1 }`; `{ factCheckSource: 1, publishDate: -1 }`. |
| `verifications` | `Verification.js` | `claimHash`; **TTL 30 days (`2,592,000s`)** on `createdAt`. |

### Redis Keys

| Pattern | TTL | Operation |
| :--- | :--- | :--- |
| `claim:{claimHash}` | `3,600s` (live) / `86,400s` (seeded) | `GET` / `SETEX` serialized verification JSON |
| `trending:{claimHash}` | `600s` sliding | `INCR` + `EXPIRE` on every claim hit |

---

## 7. Complete REST API Reference (17 Endpoints)

### Main API (`server.js` — Port `5000`)

| Method | Path | Middleware | Request / Params | Response (`200 OK`) |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/health` | — | — | `{ status: "OK", timestamp, uptime, environment, services: { ocr } }` |
| `POST` | `/api/verify` | `rateLimiter` | `{ text, userId?, location? }` | `{ status, classification, confidence_score, core_claim_extracted, explanation_english, explanation_hindi, suggested_action, sources[], cached, clustered?, processingTime }` |
| `POST` | `/api/verify/dataset` | `rateLimiter` | `{ text, userId?, location? }` | Same as above (returns `source: "verified_dataset"` & `fact_check_link` on dataset hit; falls back to `/api/verify` on miss) |
| `POST` | `/api/ocr/extract` | `multer` (10MB, `image/*`) | `multipart/form-data` (`image`) | `{ success, text, confidence, wordCount, processingTime, languages }` |
| `GET` | `/api/ocr/stats` | — | — | `{ initialized, queueSize, maxQueueSize, languages }` |
| `POST` | `/webhook` | `urlencoded` | Twilio form body (`Body`, `From`, `NumMedia`, `MediaUrl0`) | `text/xml` TwiML `<Response><Message>...</Message></Response>` |
| `POST` | `/api/webhook/whatsapp` | `urlencoded` | Same Twilio form body | `text/xml` TwiML |
| `GET` | `/api/webhook/whatsapp` | — | `?challenge=<token>` | `200` echoing `challenge` (or `403 Forbidden`) |
| `POST` | `/api/webhook/telegram` | `json` | Telegram Update `{ message }` | `200 { ok: true }` |
| `GET` | `/api/admin/trending` | — | `?limit=10` | `{ success, count, data: [...], timestamp }` |
| `GET` | `/api/admin/stats` | — | — | `{ success, data: { totalClaims, totalVerifications, breakdown, performance, timestamp } }` |
| `GET` | `/api/admin/clusters` | — | — | `{ success, count, data }` (top 20 `clusterGroup` groups with `count > 1`) |
| `GET` | `/api/admin/heatmap` | — | — | `{ success, data }` (claims aggregated by `regions` & `status`) |

### Standalone WhatsApp Service (`wtsp.js` — Port `5001`)

| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Service status, backend URL, stats, and Twilio config check |
| `GET` | `/stats` | `{ totalRequests, textMessages, imageMessages, errors, lastRequest }` |
| `POST` | `/webhook` | Twilio webhook -> proxies OCR & verification to `:5000/api` -> returns TwiML XML |

### Standalone Telegram Service (`telegram-bot.js` — Port `8050`)

| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Service status, backend URL, and message processing stats |

---

## 8. Local Setup & Running Everything

```bash
# 1. Start MongoDB (27017) & Redis (6379)

# 2. Install & seed Main Backend
cd satyabot-backend
npm install
npm run import:dataset     # Loads 26,232 rows from data/raw/factcheck_dataset.xlsx
npm run seed:cache         # Optional: seeds top 5,000 claims into MongoDB & Redis (24h TTL)

# 3. Install Telegram Microservice
cd ../satyabot-telegram
npm install

# 4. Launch services in separate terminals:
# Terminal 1 (Main API :5000):       cd satyabot-backend && npm run dev
# Terminal 2 (WhatsApp :5001):       cd satyabot-backend && npm run whatsapp
# Terminal 3 (Telegram :8050):       cd satyabot-telegram && npm start
# Terminal 4 (Webhook Tunnel):       ngrok http 5001
```

For the Chrome Extension, open `chrome://extensions/`, enable **Developer mode**, click **Load unpacked**, and select `satyabot-extension/`.

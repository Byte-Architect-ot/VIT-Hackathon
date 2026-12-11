# SatyaBot — AI-Powered Multi-Channel Fact-Checking Platform

**SatyaBot** is a modular, multi-channel misinformation detection and fact-checking platform built for the Indian digital ecosystem. It verifies text claims and image screenshots (in English and Hindi) across **WhatsApp**, **Telegram**, and a **Chrome Browser Extension (Manifest V3)** by combining a **26,232-record verified fact-check dataset**, **Redis claim caching**, **keyword-based claim clustering**, **local bilingual Tesseract OCR**, **6-source parallel real-time OSINT/news aggregation**, and **LLM semantic reasoning** (Groq LLaMA-3.3 70B / OpenAI).

---

## Table of Contents

- [1. Interview Elevator Pitch & Core Design Goals](#1-interview-elevator-pitch--core-design-goals)
- [2. System Architecture Diagram](#2-system-architecture-diagram)
- [3. Verification Request Lifecycle (Sequence Diagram)](#3-verification-request-lifecycle-sequence-diagram)
- [4. Repository Structure](#4-repository-structure)
- [5. Environment Configuration Analysis (`.env` Breakdown)](#5-environment-configuration-analysis-env-breakdown)
- [6. How Individual Services Work (Deep Dive)](#6-how-individual-services-work-deep-dive)
  - [6.1 Verification Pipeline & Resolution Funnel](#61-verification-pipeline--resolution-funnel)
  - [6.2 LLM Service (`llmService.js`)](#62-llm-service-llmservicejs)
  - [6.3 Parallel News & OSINT Aggregator (`newsService.js`)](#63-parallel-news--osint-aggregator-newsservicejs)
  - [6.4 Local Bilingual OCR Pipeline (`localOcrService.js`)](#64-local-bilingual-ocr-pipeline-localocrservicejs)
  - [6.5 Deterministic Hashing, Redis Caching & Trending (`hashGenerator.js`, `cacheService.js`)](#65-deterministic-hashing-redis-caching--trending-hashgeneratorjs-cacheservicejs)
  - [6.6 Claim Clustering & Viral Velocity (`clusterService.js`, `Claim.js`)](#66-claim-clustering--viral-velocity-clusterservicejs-claimjs)
  - [6.7 Dataset ETL, Pre-Seeding & Analytics (`importDataset.js`, `seedCache.js`, `analyzeDataset.js`)](#67-dataset-etl-pre-seeding--analytics-importdatasetjs-seedcachejs-analyzedatasetjs)
  - [6.8 Multi-Channel Touchpoints (WhatsApp, Telegram, Chrome Extension)](#68-multi-channel-touchpoints-whatsapp-telegram-chrome-extension)
- [7. Data Models & Storage Architecture (MongoDB + Redis)](#7-data-models--storage-architecture-mongodb--redis)
- [8. Complete API Reference (17 Endpoints)](#8-complete-api-reference-17-endpoints)
- [9. Local Setup & Running the Ecosystem](#9-local-setup--running-the-ecosystem)
- [10. Interview Talking Points: Trade-offs, Bottlenecks & Hardening](#10-interview-talking-points-trade-offs-bottlenecks--hardening)

---

## 1. Interview Elevator Pitch & Core Design Goals

In India, misinformation spreads rapidly via forwarded WhatsApp/Telegram messages and doctored news screenshots in both English and regional languages. Calling an LLM + multiple external APIs on every forward is slow and expensive.

SatyaBot solves this with a **tiered, cost-minimizing verification funnel**:

1. **Zero-Cost Short-Circuiting (Pre-filters & Dataset Lookup):** Greetings (`hi`, `namaste`) are intercepted at the bot edge before hitting the verification engine. Real claims first hit a **MongoDB full-text index** over **26,232 historical fact-checks** from 19 verified outlets (Fact Crescendo, Alt News, Boom Live, PIB Fact Check, etc.).
2. **Sub-Millisecond Deduplication (Redis Cache + SHA-256 Normalization):** Claims are normalized (lowercased, punctuation stripped, whitespace collapsed) into a **16-character SHA-256 hash** and checked in Redis (`claim:{hash}`). A cache hit eliminates **100% of LLM calls (2 -> 0)** and **news API calls (up to 6 -> 0)**.
3. **Paraphrase / Cluster Reuse (MongoDB Keyword Clustering):** Near-duplicate claims that miss exact hash matching are matched against previously verified `Claim` documents using keyword `$and` regex matching, reusing stored verdicts and tracking viral **query velocity** (`velocityScore`).
4. **Live Retrieval-Augmented Verification (RAG without a Vector DB):** Novel claims trigger a 2-stage LLM + OSINT pipeline: Groq `llama-3.3-70b-versatile` extracts the core 5–10 word verifiable claim, **6 external sources** (DuckDuckGo, Wikipedia, GDELT 2.0, NewsAPI, Trusted Site Search, Google Fact Check Tools) are queried concurrently via `Promise.allSettled`, and the LLM synthesizes a bilingual (**English + Hindi**) verdict fused with a **70/30 credibility score**.
5. **Local Privacy-Preserving OCR:** Image screenshots are preprocessed with `sharp` and transcribed locally via `tesseract.js` (`eng+hin`), avoiding external cloud vision latency and per-image API costs.

---

## 2. System Architecture Diagram

```mermaid
flowchart TB
    subgraph Clients["Client Channels"]
        EXT["Chrome Extension (MV3)<br/>Popup, Context Menu, DOM Scraper"]
        WA_USER["WhatsApp User<br/>(Twilio Sandbox / Webhook)"]
        TG_USER["Telegram User<br/>(Text & Screenshots)"]
    end

    subgraph Gateways["Edge / Channel Microservices"]
        WTSP["WhatsApp Microservice<br/>wtsp.js (Port 5001)<br/>TwiML XML + Source Cache"]
        TGBOT["Telegram Bot Microservice<br/>telegram-bot.js (Polling + Port 8050)<br/>Health + Source Cache"]
    end

    subgraph MainAPI["Main Verification Backend — server.js (Port 5000)"]
        direction TB
        MW["Express Middleware<br/>Helmet, CORS, 10MB JSON, Rate Limiter (100 req/min/IP)"]
        ROUTES["Routers<br/>/api/verify | /api/ocr | /api/webhook | /api/admin | /health"]
        OCR["LocalOcrService<br/>Sharp (greyscale, normalize, sharpen, <=2000px)<br/>Tesseract.js (eng+hin, max queue: 10)"]
        VER["VerificationController<br/>Funnel Orchestrator + 70/30 Score Fusion"]
        LLM["LLMService<br/>Groq (llama-3.3-70b-versatile) / OpenAI / Mock"]
        NEWS["NewsService<br/>6 Concurrent Fetchers (Promise.allSettled, 6s timeout)"]
        ADMIN["AdminController<br/>Trending, Stats, Clusters, Heatmap"]
    end

    subgraph Storage["Persistence & Caching Layer"]
        REDIS[("Redis<br/>claim:{hash} (TTL 1h / 24h)<br/>trending:{hash} (TTL 10m)")]
        MONGO[("MongoDB<br/>factcheckrecords (26,232 rows, Text Index)<br/>claims (7-day TTL)<br/>verifications (30-day TTL)")]
    end

    subgraph External["External APIs"]
        GROQ["Groq / OpenAI API"]
        OSINT["DuckDuckGo | Wikipedia | GDELT 2.0<br/>NewsAPI.org | Google Fact Check Tools"]
        TWILIO["Twilio Media & Messaging API"]
        TGAPI["Telegram Bot API"]
    end

    EXT -->|"POST /api/verify<br/>GET /api/admin/trending"| MW
    WA_USER -->|"POST /webhook"| WTSP
    WA_USER -.->|"Alt direct route:<br/>POST /webhook or /api/webhook/whatsapp"| MW
    TG_USER <-->|"Long Polling"| TGBOT
    TG_USER -.->|"Alt webhook route:<br/>POST /api/webhook/telegram"| MW

    WTSP -->|"POST /api/ocr/extract<br/>POST /api/verify/dataset"| MW
    WTSP <-->|"Download Media"| TWILIO
    TGBOT -->|"POST /api/ocr/extract<br/>POST /api/verify/dataset"| MW
    TGBOT <-->|"Download Media"| TGAPI

    MW --> ROUTES
    ROUTES --> OCR
    ROUTES --> VER
    ROUTES --> ADMIN

    VER <-->|"1. Text Index Search"| MONGO
    VER <-->|"2. Hash Cache Lookup/Set"| REDIS
    VER <-->|"3. Keyword Cluster Lookup / Upsert"| MONGO
    VER -->|"4. Extract & Verify"| LLM
    VER -->|"5. Fetch Context"| NEWS
    ADMIN <-->|"Read Aggregations"| MONGO
    ADMIN <-->|"Read Trending Keys"| REDIS

    LLM <-->|"Chat Completions"| GROQ
    NEWS <-->|"Parallel HTTP GETs"| OSINT
```

---

## 3. Verification Request Lifecycle (Sequence Diagram)

The following sequence illustrates `POST /api/verify/dataset` (used by WhatsApp and Telegram bots; `POST /api/verify` used by the Chrome Extension starts at Step 2):

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant Client as Channel (Bot / Extension)
    participant API as Express VerificationController
    participant DS as DatasetService (MongoDB Text Index)
    participant Redis as CacheService (Redis)
    participant Clust as ClusterService (MongoDB Claim)
    participant LLM as LLMService (Groq LLaMA-3.3)
    participant News as NewsService (6 Parallel APIs)

    opt Image Attachment (WhatsApp / Telegram)
        Client->>API: POST /api/ocr/extract (multipart image <=10MB)
        API-->>Client: { success, text, confidence, wordCount }
    end

    Client->>API: POST /api/verify/dataset { text, userId }

    API->>DS: searchSimilarClaims(text, limit=3)
    alt Dataset Match Found (trustScore >= 75)
        DS-->>API: Best FactCheckRecord
        API->>DS: recordUsage(recordId)
        opt Enrichment (non-blocking try/catch)
            API->>LLM: extractClaim(statement)
            API->>News: fetchRelatedNews(extractedClaim)
            API->>LLM: verifyClaim(extractedClaim, articles)
        end
        API-->>Client: 200 OK { status, source: "verified_dataset", sources, ... }
    else No Dataset Match -> Fallback to verify()
        API->>API: generateHash(text) -> 16-char SHA-256
        API->>Redis: get("claim:{hash}")
        alt Redis Cache HIT
            Redis-->>API: Cached verification JSON
            API->>Redis: incrementTrending("trending:{hash}", TTL 600s)
            API-->>Client: 200 OK { ...cached, cached: true }
        else Redis Cache MISS
            API->>Clust: findSimilarClaim(text) (AND regex on keywords)
            alt Cluster Match HIT
                Clust-->>API: Existing Claim doc
                API->>Clust: incrementQuery() (+1 velocityScore if <10m)
                API->>Redis: set("claim:{hash}", result)
                API-->>Client: 200 OK { ...result, clustered: true }
            else Full Live Verification Pipeline
                API->>LLM: extractClaim(text) [max_tokens: 50]
                LLM-->>API: extractedClaim (5-10 words)
                API->>News: fetchRelatedNews(extractedClaim) [Promise.allSettled, 6s]
                News-->>API: { sources, credibilityScore, articles }
                API->>LLM: verifyClaim(extractedClaim, articles) [max_tokens: 800, temp: 0.2]
                LLM-->>API: { classification, status, confidence_score, explanation_en/hi, ... }
                API->>API: Fuse Confidence (70% LLM + 30% News for Dynamic News)
                API->>Clust: Upsert Claim doc (7-day TTL)
                API->>Redis: set("claim:{hash}", finalResult, TTL 3600s) + incrementTrending
                API-->>Client: 200 OK { ...finalResult, cached: false }
            end
        end
    end
```

---

## 4. Repository Structure

```text
vit/
├── README.md                              # System & interview architecture documentation
├── bot.md                                 # Original WhatsApp Gemini prototype specification
├── document.txt                           # Quick setup & execution notes
├── info.md                                # Verified repository metrics & benchmark commands
├── .script-cleaner/                       # Utility scripts for stripping comments/emojis
│
├── satyabot-backend/                      # Core Express API + WhatsApp standalone webhook
│   ├── server.js                          # Main API server (Port 5000)
│   ├── wtsp.js                            # Standalone Twilio WhatsApp microservice (Port 5001)
│   ├── run.sh                             # Bootstrap script (install -> import -> analyze -> start)
│   ├── eng.traineddata                    # Tesseract English language model (~5.20 MB)
│   ├── hin.traineddata                    # Tesseract Hindi language model (~1.65 MB)
│   ├── package.json                       # Backend dependencies & npm scripts
│   ├── .env / .env.example                # Backend & WhatsApp environment variables
│   ├── test_fmt.js                        # Manual formatter test for WA & TG replies
│   ├── test_webhook.js                    # Manual POST test for /api/webhook/telegram
│   ├── data/raw/factcheck_dataset.xlsx    # 11.46 MB dataset (26,232 Indian fact-check records)
│   ├── logs/                              # Winston log outputs (combined.log, error.log)
│   └── src/
│       ├── config/
│       │   ├── constants.js               # Status enums, TTLs, 35 trusted domains, LLM/limit configs
│       │   ├── database.js                # Mongoose connection pool (maxPoolSize: 10)
│       │   └── redis.js                   # node-redis v4 client & backoff reconnect strategy
│       ├── controllers/
│       │   ├── verificationController.js  # /api/verify and /api/verify/dataset orchestration
│       │   ├── webhookController.js       # In-process WhatsApp & Telegram webhook handlers
│       │   └── adminController.js         # /api/admin/* analytics aggregations
│       ├── middleware/
│       │   ├── errorHandler.js            # Global error mapper (Validation, 11000, JWT, 500)
│       │   └── rateLimiter.js             # express-rate-limit (100 req/min/IP)
│       ├── models/
│       │   ├── Claim.js                   # Verified claims + velocity tracking (7-day TTL)
│       │   ├── FactCheckRecord.js         # Historical dataset schema + full-text index
│       │   └── Verification.js            # Per-request audit log (30-day TTL)
│       ├── routes/
│       │   ├── verification.routes.js     # POST /, POST /dataset (rate-limited)
│       │   ├── ocr.routes.js              # POST /extract (Multer 10MB), GET /stats
│       │   ├── webhook.routes.js          # GET/POST /whatsapp, POST /telegram
│       │   └── admin.routes.js            # GET /trending, /stats, /clusters, /heatmap
│       ├── scripts/
│       │   ├── importDataset.js           # Excel -> MongoDB bulkWrite ETL (100 rows/batch)
│       │   ├── seedCache.js               # Pre-warms MongoDB Claims & Redis (24h TTL)
│       │   └── analyzeDataset.js          # Aggregation report across labels, sources, regions
│       ├── services/
│       │   ├── cacheService.js            # Redis get/set & 10-min trending counters
│       │   ├── clusterService.js          # Stopword-filtered regex keyword clustering
│       │   ├── datasetService.js          # MongoDB $text search (trustScore >= 75)
│       │   ├── llmService.js              # Groq / OpenAI / Mock claim extraction & verification
│       │   ├── localOcrService.js         # Sharp preprocessing + Tesseract.js worker
│       │   ├── newsService.js             # 6-way parallel OSINT/News fetcher & tier scorer
│       │   ├── llmService.backup.js       # Earlier HTTP-based OpenAI/Groq LLM implementation
│       │   ├── riskAssessmentService.js.save # Saved pre-filter heuristic draft (not active)
│       │   └── trainingService.js         # Empty placeholder file (0 bytes)
│       └── utils/
│           ├── hashGenerator.js           # Deterministic 16-char SHA-256 claim normalizer
│           ├── logger.js                  # Winston console + file logger
│           └── translator.js              # Google Translate wrapper (translatte en->hi)
│
├── satyabot-telegram/                     # Standalone Telegram Bot microservice
│   ├── telegram-bot.js                    # Long-polling Telegram bot + Express /health (Port 8050)
│   ├── package.json                       # Telegram bot dependencies
│   ├── Readme.md                          # Telegram quickstart
│   └── .env                               # Telegram bot token & backend URL
│
└── satyabot-extension/                    # Chrome Extension (Manifest V3)
    ├── manifest.json                      # Permissions: contextMenus, notifications; host: localhost:5000
    ├── background.js                      # Service worker: right-click "Verify claim with SatyaBot"
    ├── utils/api.js                       # Fetch wrapper -> POST /api/verify & GET /api/admin/trending
    ├── content/
    │   ├── content.js                     # Twitter, Facebook, WhatsApp Web & news headline scanner
    │   └── content.css                    # Styles for inline badges & forwarded message warnings
    ├── popup/
    │   ├── popup.html                     # Extension popup UI
    │   ├── popup.js                       # Manual claim submission, EN/HI tabs, source cards
    │   └── popup.css                      # Glassmorphic dark theme styling
    └── assets/                            # Extension icons (16, 48, 128 px)
```

---

## 5. Environment Configuration Analysis (`.env` Breakdown)

> **Security Note:** Actual credentials from local `.env` files are intentionally redacted below. Never commit live API keys or tokens to version control.

### A. Main Backend & WhatsApp Service (`satyabot-backend/.env` & `.env.example`)

| Variable | Configured / Example Value | Used By | Purpose & Code Notes |
| :--- | :--- | :--- | :--- |
| `PORT` | `5000` | `server.js` | HTTP port for the Main Express API. |
| `WHATSAPP_SERVER_PORT` | `5001` | `wtsp.js` | HTTP port for the standalone Twilio WhatsApp webhook server. |
| `BACKEND_API_URL` | `http://localhost:5000/api` | `wtsp.js` | Target base URL that `wtsp.js` calls for `/ocr/extract` and `/verify/dataset`. |
| `NODE_ENV` | `development` | `server.js`, `errorHandler.js` | Controls stack-trace exposure in error JSON and `/health` output. |
| `MONGODB_URI` | `mongodb://localhost:27017/satyabot` | `database.js` | Primary MongoDB connection string (`maxPoolSize: 10`). |
| `MONGODB_TEST_URI` | `mongodb://localhost:27017/satyabot_test` | `.env` / `.env.example` | Reserved test database URI for automated tests. |
| `REDIS_HOST` | `localhost` | `redis.js` | Redis server hostname. |
| `REDIS_PORT` | `6379` | `redis.js` | Redis server port. |
| `REDIS_PASSWORD` | *(empty)* | `redis.js` | Optional Redis auth password (`undefined` when empty). |
| `CACHE_TTL` | `3600` | `constants.js` | Default Redis claim TTL in seconds (1 hour). `seedCache.js` multiplies this by 24 (86,400s). |
| `LLM_PROVIDER` | `groq` *(example: `openai`)* | `llmService.js` | Selects `groq`, `openai`, or falls back to `mock` if keys are missing. |
| `GROQ_API_KEY` | `<your_groq_api_key>` | `llmService.js` | API key for `groq-sdk` inference. |
| `OPENAI_API_KEY` | `<your_openai_key>` | `llmService.js` | Used when `LLM_PROVIDER=openai`. |
| `LLM_MODEL` | `llama-3.3-70b-versatile` | `llmService.js` | Model identifier passed to Groq/OpenAI chat completions. |
| `LLM_MAX_TOKENS` | `500` | `.env` | Declared in `.env`, though `llmService.js` currently reads `LLM.MAX_TOKENS` (`800`) from `src/config/constants.js`. |
| `LLM_TIMEOUT` | `15000` | `.env` | Declared in `.env`; `constants.js` hardcodes `LLM.TIMEOUT = 15000`. |
| `NEWS_API_KEY` | `<your_newsapi_key>` | `newsService.js` | API key for NewsAPI.org (`/v2/everything`). Fetcher skips gracefully if unset. |
| `GDELT_API_ENDPOINT` | `https://api.gdeltproject.org/api/v2/doc/doc` | `newsService.js` | GDELT 2.0 Document API endpoint. |
| `GOOGLE_NEWS_API` | `https://newsapi.org/v2/everything` | `newsService.js` | NewsAPI endpoint URL. |
| `GEMINI_API_KEY` | `<your_gemini_api_key>` | `newsService.js` | Fallback key for `googleFactCheckKey` if `GOOGLE_FACTCHECK_API_KEY` is unset (also used in earlier Gemini prototype specs). |
| `GOOGLE_FACTCHECK_API_KEY` | `<your_google_factcheck_key>` | `newsService.js` | API key for Google Fact Check Tools (`claims:search`). |
| `TWILIO_ACCOUNT_SID` | `<your_twilio_sid>` | `wtsp.js`, `webhookController.js` | Used as HTTP Basic Auth username when downloading protected Twilio media URLs. |
| `TWILIO_AUTH_TOKEN` | `<your_twilio_token>` | `wtsp.js`, `webhookController.js` | Used as HTTP Basic Auth password when downloading Twilio media. |
| `WHATSAPP_NUMBER` | `<your_whatsapp_number>` | `.env` / `.env.example` | Reference sender number for Twilio WhatsApp configuration. |
| `RATE_LIMIT_WINDOW_MS` | `60000` | `rateLimiter.js` | Sliding window duration (60 seconds) for `/api/verify*`. |
| `RATE_LIMIT_MAX_REQUESTS` | `100` | `rateLimiter.js` | Max verification requests per IP per window. |
| `ADMIN_SECRET_KEY` | `<your_admin_secret>` | `.env` / `.env.example` | Defined for admin dashboard protection (note: not yet enforced by middleware on `/api/admin/*`). |
| `OCR_MAX_QUEUE_SIZE` | `10` | `.env` | Target OCR concurrency cap (`localOcrService.js` sets `this.maxQueueSize = 10` directly). |
| `OCR_LANGUAGES` | `eng+hin` | `.env` | Target Tesseract languages (`localOcrService.js` sets `'eng+hin'` directly). |
| `LOG_LEVEL` | `info` *(optional, code default)* | `logger.js` | Controls Winston log verbosity. |
| `TELEGRAM_BOT_TOKEN` | `<your_telegram_token>` *(optional)* | `webhookController.js` | Needed only if using the Main Backend webhook route (`POST /api/webhook/telegram`) instead of `satyabot-telegram/`. |

### B. Telegram Microservice (`satyabot-telegram/.env`)

| Variable | Configured Value | Used By | Purpose |
| :--- | :--- | :--- | :--- |
| `TELEGRAM_BOT_TOKEN` | `<your_telegram_bot_token>` | `telegram-bot.js` | Token for `node-telegram-bot-api` long polling. |
| `BACKEND_API_URL` | `http://localhost:5000/api` | `telegram-bot.js` | Main Backend base URL for OCR and verification calls. |
| `PORT` | `8050` *(code default)* | `telegram-bot.js` | Port for the Telegram service's Express `/health` server. |
| `GEMINI_API_KEY` | *(commented out)* | — | Leftover from initial Gemini-direct bot prototype; verification is delegated to the backend. |

---

## 6. How Individual Services Work (Deep Dive)

### 6.1 Verification Pipeline & Resolution Funnel

Implemented in `satyabot-backend/src/controllers/verificationController.js`:

1. **Dataset-First Route (`verifyWithDataset` -> `POST /api/verify/dataset`):**
   - Queries `datasetService.searchSimilarClaims(text, 3)` using MongoDB `$text` search filtered by `trustScore >= 75`, sorted by `textScore`.
   - **On match:** Increments `usedInVerification` on the `FactCheckRecord`, then attempts a live LLM + News enrichment pass (`extractClaim` -> `fetchRelatedNews` -> `verifyClaim`) inside a `try/catch` so the user gets rich bilingual explanations and fresh corroborating links alongside the authoritative dataset verdict. If enrichment fails, it gracefully degrades to templated English/Hindi explanations using the dataset's `factCheckSource` and `label`.
   - **On miss:** Falls through to `verify()`.

2. **Core Verification Route (`verify` -> `POST /api/verify`):**
   - **Stage 1 — Exact Hash Cache:** Generates a 16-char SHA-256 hash (`generateHash(text)`). Checks Redis `claim:{hash}`. On hit, increments `trending:{hash}`, writes an audit entry to `Verification` (`cacheHit: true`), and returns immediately.
   - **Stage 2 — Cluster Similarity:** Calls `clusterService.findSimilarClaim(text)`. On hit, increments `queryCount` and `velocityScore` via `similarClaim.incrementQuery()`, warms Redis for the new `claimHash`, and returns (`clustered: true`).
   - **Stage 3 — Live Extraction, Retrieval & Verification:**
     1. `llmService.extractClaim(text)` distills noisy WhatsApp forwards into a 5–10 word core factual statement.
     2. `newsService.fetchRelatedNews(extractedClaim)` gathers up to 8 deduplicated articles and calculates `credibilityScore`.
     3. `llmService.verifyClaim(extractedClaim, articles)` returns structured JSON with classification, status, confidence, EN/HI explanations, and suggested action.
   - **Stage 4 — Confidence Fusion Formula:**
     - If `classification === "General Fact"`: `mergedConfidence = llmConfidence` (relies on LLM parametric knowledge for timeless facts like national capitals or current heads of state).
     - If `classification === "Opinion"`: `mergedConfidence = 0`.
     - If `classification === "Dynamic News"`:
       $$\text{mergedConfidence} = \text{round}(\text{llmConfidence} \times 0.7 + \text{newsCredibility} \times 0.3)$$
   - **Stage 5 — Persistence & Cache Write-Back:** Upserts the `Claim` in MongoDB (with `clusterGroup` and `$addToSet` on `regions`), caches the final result in Redis (`CACHE_TTL = 3600s`), increments the trending counter, and logs metrics (`llmCalls: 2`, `newsApiCalls`, `processingTime`) to `Verification`.

---

### 6.2 LLM Service (`llmService.js`)

- **Providers:** Supports `groq` (default via `groq-sdk`, model `llama-3.3-70b-versatile`), `openai` (via Axios `POST https://api.openai.com/v1/chat/completions`), and automatic `mock` fallback if no API key is present.
- **Two-Prompt Architecture:**
  - `extractClaim(userText)`: `max_tokens: 50`, `temperature: 0.2`. Extracts a concise verifiable statement; falls back to `userText.substring(0, 100)` on error.
  - `verifyClaim(userClaim, trustedContext)`: `max_tokens: 800`, `temperature: 0.2`. Instructs the LLM to classify the claim into **3 categories** before judging:
    1. **General Fact** (timeless/established facts — answered from pre-trained knowledge with 95–100 confidence).
    2. **Dynamic News** (recent events/forwards — strictly cross-referenced against `TRUSTED_CONTEXT`).
    3. **Opinion** (subjective views — marked `OPINION` with `confidence_score: 0`).
- **Output Hardening:** Strips markdown fences (` ```json `), extracts the first `{...}` JSON block via regex, validates required fields (`status`, `confidence_score`), and returns a safe `UNVERIFIED` bilingual fallback object if parsing or API calls fail.

---

### 6.3 Parallel News & OSINT Aggregator (`newsService.js`)

Queries **6 external sources simultaneously** using `Promise.allSettled` with a **6,000 ms** timeout per request so one slow or failing API never stalls the pipeline:

| # | Fetcher | Endpoint / Mechanism | Assigned Credibility Tier |
| :--- | :--- | :--- | :--- |
| 1 | **DuckDuckGo Instant Answer** | `https://api.duckduckgo.com/` (`format=json`) | `medium` |
| 2 | **Wikipedia Search + REST Summary** | `en.wikipedia.org/w/api.php` -> `/api/rest_v1/page/summary/` (top 3) | `high` |
| 3 | **GDELT 2.0 Doc API** | `ArtList` mode, `timespan=7d`, `maxrecords=5` | `high` / `medium` / `low` by domain |
| 4 | **Google News API (NewsAPI.org)** | `/v2/everything` filtered to 21 trusted domains | `high` / `medium` / `low` by domain |
| 5 | **Trusted Site Search** | DuckDuckGo query scoped via `site:` across 8 priority outlets (`reuters.com`, `apnews.com`, `bbc.com`, `thehindu.com`, `indianexpress.com`, `ndtv.com`, `pib.gov.in`, `aljazeera.com`) | `high` / `medium` / `low` by domain |
| 6 | **Google Fact Check Tools API** | `factchecktools.googleapis.com/v1alpha1/claims:search` | `high` (includes publisher `textualRating`) |

**Post-Processing & Scoring:**
- **Keyword Extraction:** Strips punctuation and 40+ common stop words, keeping the top 6 words >2 chars.
- **Deduplication & Ranking:** Sorts by tier (`high: 3`, `medium: 2`, `low: 1`), deduplicates by lowercase URL/title, and caps at `limit = 8` sources.
- **Credibility Score (`0–100`):** Returns `100` immediately if any `high`-tier news outlet or Wikipedia summary is present; otherwise computes a weighted tier ratio (`max 60`) plus diversity bonuses for GDELT (`+8`), Google News (`+10`), Trusted Search (`+7`), Google Fact Check (`+12`), and multi-API agreement (`+4` to `+10`).

---

### 6.4 Local Bilingual OCR Pipeline (`localOcrService.js`)

- **Initialization:** Bootstrapped at server startup (`server.js`) using `Tesseract.createWorker('eng+hin')` backed by local `eng.traineddata` (5.20 MB) and `hin.traineddata` (1.65 MB) files.
- **Backpressure Control:** Maintains an in-memory `processingQueue` counter capped at `maxQueueSize = 10` to prevent CPU/RAM exhaustion from concurrent Tesseract WASM/native executions.
- **Image Preprocessing (`sharp`):** Converts incoming image buffers to `greyscale()`, applies histogram `normalize()` and `sharpen()`, and downscales oversized images to a maximum height of `2000px` (`fit: 'inside', withoutEnlargement: true`).
- **Text Sanitization & Quality Gate:** `cleanExtractedText()` collapses whitespace and retains ASCII + Devanagari Unicode (`\u0900-\u097F`) punctuation. Rejects images with `< 10` characters and `< 50%` confidence. Channel handlers apply stricter warnings (`< 60%` on WhatsApp in `webhookController.js`, `< 50%` in `wtsp.js`, `< 40%` on Telegram in `telegram-bot.js`).

---

### 6.5 Deterministic Hashing, Redis Caching & Trending (`hashGenerator.js`, `cacheService.js`)

- **Claim Normalization (`hashGenerator.js`):**
  1. Lowercase text
  2. Strip punctuation (`[^\w\s]`)
  3. Collapse multiple spaces to single space & trim
  4. Compute SHA-256 and take the first **16 hex characters** (64-bit prefix).
  - *Result:* `"MODI is PM of India!!"` and `"modi is pm of india"` map to the exact same `claimHash`.
- **Redis Keys:**
  - `claim:{claimHash}`: JSON verification payload, `TTL = 3600s` (or `86400s` when seeded via `seedCache.js`).
  - `trending:{claimHash}`: Atomic counter incremented via `INCR` with a sliding `EXPIRE` of `600s` (10 minutes). `getTrending()` scans `trending:*` and sorts descending by `queryCount`.
- **Fail-Open Behavior:** `CacheService` catches all Redis errors and returns `null`/`false`/`[]` so Redis downtime degrades latency gracefully instead of crashing verification requests.

---

### 6.6 Claim Clustering & Viral Velocity (`clusterService.js`, `Claim.js`)

> **Important Code Reality:** `clusterService.js` implements **application-level semantic/keyword claim clustering**, *not* Node.js `cluster` multi-process load balancing.

- **How Clustering Works:**
  1. `_extractKeywords()` splits text on whitespace, filters out short words (`length <= 3`) and stop words, and takes the first **5 keywords**.
  2. `findSimilarClaim()` runs a MongoDB query requiring **ALL** extracted keywords (`$and` of case-insensitive `$regex` conditions) to match `Claim.extractedClaim`, returning the most recent match.
  3. `generateClusterId()` sorts those keywords alphabetically and joins them with `_` (stored in `Claim.clusterGroup` for `/api/admin/clusters` grouping).
- **Viral Velocity (`Claim.incrementQuery()`):** Increments `queryCount` by 1 and, if `lastQueried` was within the last **10 minutes**, increments `velocityScore` by 1—enabling real-time detection of surging viral rumors.

---

### 6.7 Dataset ETL, Pre-Seeding & Analytics (`importDataset.js`, `seedCache.js`, `analyzeDataset.js`)

The repository ships with `satyabot-backend/data/raw/factcheck_dataset.xlsx` (**11.46 MB**, **26,232 records** across **19 fact-checking sources** and **9 Indian languages**: English, Tamil, Hindi, Malayalam, Gujarati, Odia, Bangla, Assamese, Telugu).

- `npm run import:dataset` (`importDataset.js`): Parses Excel sheets, standardizes labels (`FAKE` -> `FALSE`, `REAL` -> `TRUE`), computes `claimHash` and keywords, assigns publisher trust scores (`PIB Fact Check: 100`, `Alt News: 95`, `Boom Live: 95`, `AFP Fact Check: 95`, `Fact Crescendo: 90`, `Newschecker: 90`, `IFCN: 90`, default `75`), and upserts in **100-record `bulkWrite` batches**.
- `npm run seed:cache` (`seedCache.js`): Fetches up to **5,000** `FALSE`/`TRUE` records with `trustScore >= 80`, migrates them into the `Claim` collection, and warms Redis with a **24-hour TTL (`CACHE.TTL * 24`)**.
- `npm run analyze:dataset` (`analyzeDataset.js`): Runs MongoDB aggregation pipelines printing distributions across labels, sources, regions, platforms, categories, languages, content types, and top 20 keywords.

---

### 6.8 Multi-Channel Touchpoints (WhatsApp, Telegram, Chrome Extension)

1. **WhatsApp (`wtsp.js` on Port `5001` OR `webhookController.js` on Port `5000`):**
   - `wtsp.js` runs as an independent Express service receiving Twilio `application/x-www-form-urlencoded` webhooks at `POST /webhook`.
   - Intercepts greetings (`hi`, `hello`, `namaste`, etc.) immediately.
   - Supports interactive follow-up: replying `sources` reads the user's last verified sources from an in-memory `Map` (`userSourcesCache`).
   - Downloads Twilio media (`MediaUrl0`) using Basic Auth (`TWILIO_ACCOUNT_SID`/`TWILIO_AUTH_TOKEN`), sends it to `POST /api/ocr/extract`, then verifies extracted text (+ caption) via `POST /api/verify/dataset`.
   - Wraps responses in XML-escaped TwiML (`<Response><Message>...</Message></Response>`) and automatically splits replies exceeding **1,500 characters** at `\n\n` paragraph boundaries.
   - *(Note: `server.js` also exposes in-process `POST /webhook` and `POST /api/webhook/whatsapp` routes via `webhookController.js`, allowing single-process deployment if preferred.)*

2. **Telegram (`satyabot-telegram/telegram-bot.js` + Port `8050`):**
   - Uses `node-telegram-bot-api` in **long-polling mode** (no ngrok needed for Telegram) alongside a lightweight Express `/health` server on port `8050`.
   - Handles text, photos (highest resolution `msg.photo[msg.photo.length - 1]`), and image documents (`msg.document`), plus `/stats`, greetings, and `sources` follow-ups via an in-memory `userSourcesCache`.
   - Rejects OCR extractions under `10` chars or `< 40%` confidence and formats Markdown replies with English + Hindi findings.
   - *(Note: `webhookController.js` also provides `POST /api/webhook/telegram` for webhook-based Telegram setups.)*

3. **Chrome Extension Manifest V3 (`satyabot-extension/`):**
   - **Popup (`popup.html`, `popup.js`):** Manual claim input box calling `POST /api/verify`, displaying animated confidence score, English/Hindi explanation tabs, suggested action banner, and clickable source cards colored by `credibilityTier`.
   - **Background Worker (`background.js`):** Registers right-click context menu `"Verify claim with SatyaBot"` on selected text and renders verdict via Chrome Desktop Notifications (`chrome.notifications`).
   - **Content Script (`content.js`):** Runs on `<all_urls>` with a `MutationObserver`. Targets Twitter (`[data-testid="tweetText"]`), Facebook (`[data-ad-preview="message"]`), WhatsApp Web (`.copyable-text span` marked `Forwarded`), and generic news headlines (`h1, h2, h3`), injecting inline verdict badges or red alert banners for `FAKE` forwarded messages.

---

## 7. Data Models & Storage Architecture (MongoDB + Redis)

### MongoDB Collections

| Collection / Model | Key Fields | Indexes & TTL Policies |
| :--- | :--- | :--- |
| `claims` (`Claim.js`) | `claimHash` (unique), `originalText` (max 5000), `extractedClaim`, `status` (`FAKE` \| `TRUE` \| `UNVERIFIED`), `confidenceScore` (0–100), `explanationEnglish`, `explanationHindi`, `suggestedAction`, `trustedContext[]`, `clusterGroup`, `regions[]`, `queryCount`, `velocityScore`, `lastQueried` | • Unique index on `claimHash`<br>• Index on `clusterGroup`<br>• Compound index `{ velocityScore: -1, updatedAt: -1 }`<br>• **TTL Index:** `createdAt` expires after **7 days (`604,800s`)** |
| `factcheckrecords` (`FactCheckRecord.js`) | `originalId` (unique), `authorName`, `factCheckSource`, `sourceType` (`IFCN` \| `Independent` \| `News Organization` \| `Government`), `statement`, `statementEnglish`, `factCheckLink`, `newsCategory`, `language`, `region`, `platform`, `contentType { text, video, image }`, `label` (`FALSE` \| `TRUE` \| `MISLEADING` \| `UNVERIFIED` \| `SATIRE`), `claimHash`, `extractedKeywords[]`, `trustScore`, `usedInVerification` | • **Full-Text Index:** `{ statement: 'text', statementEnglish: 'text' }` (`language_override: 'text_language'`)<br>• Compound `{ label: 1, region: 1 }`<br>• Compound `{ factCheckSource: 1, publishDate: -1 }` |
| `verifications` (`Verification.js`) | `claimHash`, `userId`, `userMessage`, `processingTime` (ms), `cacheHit`, `llmCalls`, `newsApiCalls`, `result { status, confidence, explanation }`, `userLocation` | • Index on `claimHash`<br>• **TTL Index:** `createdAt` expires after **30 days (`2,592,000s`)** |

### Redis Key Namespaces

| Key Pattern | Type | TTL | Purpose |
| :--- | :--- | :--- | :--- |
| `claim:{claimHash}` | String (JSON) | `3,600s` (1 hr) default; `86,400s` (24 hr) if seeded | Caches complete verification response payload |
| `trending:{claimHash}` | Integer Counter | `600s` (10 min) sliding | Tracks short-term query frequency for `/api/admin/trending` |

---

## 8. Complete API Reference (17 Endpoints)

### Service 1: Main Backend API (`server.js` — Port `5000`)

#### Health & Root

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Returns `{ status: "OK", timestamp, uptime, environment, services: { ocr: { initialized, queueSize, maxQueueSize, languages } } }` |

#### Verification Endpoints (`/api/verify` — Protected by `rateLimiter`: 100 req/min/IP)

| Method | Endpoint | Request Body | Response (`200 OK`) |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/verify` | `{ "text": "string (required)", "userId": "string (opt)", "location": "string (opt)" }` | `{ status, classification, confidence_score, core_claim_extracted, explanation_english, explanation_hindi, suggested_action, sources: [{ title, source, url, credibilityTier, apiSource }], cached, clustered?, processingTime }` |
| `POST` | `/api/verify/dataset` | `{ "text": "string (required)", "userId": "string (opt)", "location": "string (opt)" }` | Checks `FactCheckRecord` first (`source: "verified_dataset"`, `fact_check_link`); falls back to `/api/verify` pipeline on miss. |

*Error Responses:* `400 { error: "Text is required", code: "MISSING_TEXT" }`, `429 { error: "...", code: "RATE_LIMIT_EXCEEDED" }`.

#### OCR Endpoints (`/api/ocr`)

| Method | Endpoint | Request | Response (`200 OK`) |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/ocr/extract` | `multipart/form-data` with field `image` (`image/*`, max **10 MB**, memory storage) | `{ success, text, confidence, wordCount, processingTime, languages }` |
| `GET` | `/api/ocr/stats` | — | `{ initialized, queueSize, maxQueueSize, languages }` |

#### Webhook Endpoints (`/api/webhook` & Root `/webhook`)

| Method | Endpoint | Request | Response |
| :--- | :--- | :--- | :--- |
| `POST` | `/webhook` | Twilio WhatsApp form payload (`Body`, `From`, `ProfileName`, `NumMedia`, `MediaUrl0`, `MediaContentType0`) | `200 text/xml` TwiML `<Response><Message>...</Message></Response>` (split at <=1500 chars) |
| `POST` | `/api/webhook/whatsapp` | Same Twilio payload (mounted via `webhook.routes.js`) | `200 text/xml` TwiML |
| `GET` | `/api/webhook/whatsapp` | Query `?challenge=<token>` | `200` echoes `challenge` (or `403 Forbidden`) |
| `POST` | `/api/webhook/telegram` | Telegram Update JSON (`{ message: { chat, from, text, photo, caption } }`) | `200 { ok: true }` (sends reply asynchronously via Telegram Bot API) |

#### Admin Analytics Endpoints (`/api/admin`)

| Method | Endpoint | Query Params | Response (`200 OK`) |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/admin/trending` | `limit` (default `10`) | `{ success: true, count, data: [{ claimHash, extractedClaim, status, queryCount, velocityScore, confidenceScore, lastQueried, regions }], timestamp }` |
| `GET` | `/api/admin/stats` | — | `{ success: true, data: { totalClaims, totalVerifications, breakdown: { fake, true, unverified }, performance: { avgProcessingTimeMs, cacheHitRate }, timestamp } }` *(note: performance metrics average the 5 most recent `Verification` docs)* |
| `GET` | `/api/admin/clusters` | — | `{ success: true, count, data }` (top 20 `clusterGroup` aggregations with `count > 1`, sorted by `totalQueries` desc) |
| `GET` | `/api/admin/heatmap` | — | `{ success: true, data }` (MongoDB aggregation unwinding `Claim.regions` grouped by region & status) |

---

### Service 2: Standalone WhatsApp Webhook (`wtsp.js` — Port `5001`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Returns `{ status, backend, timestamp, stats, twilioConfigured }` |
| `GET` | `/stats` | Returns `{ totalRequests, textMessages, imageMessages, errors, lastRequest }` |
| `POST` | `/webhook` | Twilio webhook handler; proxies OCR & verification to Main API (`BACKEND_API_URL`) and returns TwiML XML |

---

### Service 3: Standalone Telegram Bot (`telegram-bot.js` — Port `8050`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Returns `{ status, timestamp, backendConnected, stats }` while bot runs via Telegram long polling |

---

## 9. Local Setup & Running the Ecosystem

### Prerequisites
- **Node.js** v18+
- **MongoDB** running locally on `localhost:27017`
- **Redis** running locally on `localhost:6379`
- API Keys: Groq (`GROQ_API_KEY`), optionally NewsAPI (`NEWS_API_KEY`), Google Fact Check / Gemini (`GOOGLE_FACTCHECK_API_KEY` / `GEMINI_API_KEY`), Twilio (`TWILIO_*`), and Telegram (`TELEGRAM_BOT_TOKEN`).

### 1. Install Dependencies & Seed Data

```bash
# Main Backend
cd satyabot-backend
npm install

# Import 26,232 fact-check records into MongoDB
npm run import:dataset

# Optional: inspect dataset statistics & warm Redis cache (top 5,000 records for 24h)
npm run analyze:dataset
npm run seed:cache

# Telegram Microservice
cd ../satyabot-telegram
npm install
```

### 2. Start Services

Run each service in a separate terminal:

```bash
# Terminal 1: Main Backend API (Port 5000)
cd satyabot-backend
npm run dev          # or: npm start

# Terminal 2: Standalone WhatsApp Webhook Server (Port 5001)
cd satyabot-backend
npm run whatsapp     # runs: node wtsp.js

# Terminal 3: Telegram Bot Microservice (Polling + Health on Port 8050)
cd satyabot-telegram
npm start            # runs: node telegram-bot.js

# Terminal 4 (Optional for Twilio WhatsApp): Expose port 5001 (or 5000 for /api/webhook/whatsapp)
ngrok http 5001
```

### 3. Load the Chrome Extension
1. Open Chrome and go to `chrome://extensions/`.
2. Enable **Developer mode**.
3. Click **Load unpacked** and select the `satyabot-extension/` folder.
4. Click the extension icon to verify claims manually, or highlight text on any webpage -> Right-click -> **Verify claim with SatyaBot**.

---

## 10. Interview Talking Points: Trade-offs, Bottlenecks & Hardening

If asked to critique or scale this architecture in a system design interview, highlight these concrete, code-grounded observations:

1. **Why MongoDB `$text` + SHA-256 + Keyword `$and` Regex instead of a Vector DB?**
   - *Pros:* Zero external vector DB operational overhead; deterministic SHA-256 caching gives $O(1)$ exact/punctuation-invariant hits; MongoDB `$text` indexes 26k+ records natively in RAM.
   - *Trade-off / Scaling Limit:* `clusterService.js` builds dynamic `$and` `$regex` queries on `extractedClaim`, which perform collection/index scans and miss true semantic synonyms (e.g., `"curfew"` vs `"lockdown"`). At 1M+ claims, replacing `ClusterService` with dense embeddings + pgvector/Qdrant/Atlas Vector Search would dramatically improve recall.
2. **`Promise.allSettled` for External OSINT Resilience:**
   - News/fact-check APIs have unpredictable latency and rate limits. Using `Promise.allSettled` with a 6s Axios timeout ensures a single 429/500 from NewsAPI or GDELT never fails the overall verification.
3. **Local Tesseract OCR vs. Cloud Vision APIs:**
   - *Pros:* Zero marginal API cost and user screenshots never leave the server (privacy).
   - *Trade-off:* `localOcrService.js` initializes a **single** `this.worker` instance (despite defining an unused `workerPool` config object) and caps concurrency at 10 via `processingQueue`. Under heavy image load, CPU-bound OCR would block throughput and should be offloaded to a dedicated worker pool (BullMQ + Redis workers or `Tesseract.createScheduler()`).
4. **Synchronous Webhook Latency Risk (Twilio 15s Timeout):**
   - Both `wtsp.js` and `webhookController.js` execute OCR + LLM + News synchronously inside the `POST /webhook` HTTP cycle before returning TwiML. If cold verification exceeds Twilio's ~15-second webhook timeout, Twilio drops the connection. Production hardening would return an immediate `200 OK` acknowledgement and push the result asynchronously via Twilio's REST Messages API.
5. **Security & Operational Gaps to Mention Candidly:**
   - **Unprotected Admin Routes:** `ADMIN_SECRET_KEY` is defined in `.env`, but `admin.routes.js` has no auth middleware guarding `/api/admin/*`.
   - **Unverified Twilio/Telegram Webhook Signatures:** `POST /webhook` does not validate `X-Twilio-Signature` headers, and `POST /api/webhook/telegram` does not check `X-Telegram-Bot-Api-Secret-Token`.
   - **Redis `KEYS` Command in `getTrending()`:** `cacheService.js` uses `client.keys('trending:*')`, which is $O(N)$ blocking in Redis. At scale, replace with a Redis Sorted Set (`ZINCRBY` + `ZREVRANGE`).
   - **In-Memory `userSourcesCache`:** Both `wtsp.js` and `telegram-bot.js` store per-user sources in a process-local `Map` without eviction/TTL, which grows unbounded and does not share state across multiple instances.
   - **Config Drift:** `.env` sets `LLM_MAX_TOKENS=500` and `OCR_LANGUAGES=eng+hin`, while `constants.js` and `localOcrService.js` hardcode `800` and `'eng+hin'`; `llmService.js` and `newsService.js` are stateful singletons, while `package.json` defines `"test": "jest"` with no `*.test.js` suites written yet.

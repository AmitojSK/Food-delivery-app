# Session Handoff — Food Delivery App + Interview Notes

**Purpose:** paste this (or point a new Claude Code session at it) to resume the long-running work on the food-delivery microservices app **and** its separate interview-notes repo. Written 2026-12-04. Everything described is **committed + pushed** in both repos (clean working trees).

---

## 0. How to use this
This is an open-ended maintenance collaboration: answer the user's questions about the system, keep the **interview notes** precisely matching the real code, and make app changes they request. Read `DEPLOYMENT_HANDOFF.md` (repo root) and the memory `MEMORY.md` for deeper history — but note the dated blocks in `DEPLOYMENT_HANDOFF.md` are **stale** (they predate this session's work; this file is the latest truth).

## 1. CRITICAL working style (do not violate)
- **The user commits and pushes themselves.** Give a **one-line commit message**; NEVER run `git commit` / `git push` / stash / reset / switch branches.
- **Two separate git repos:**
  - App: `D:\Food delivery App` — branch **`develop`** (main branch for PRs is `develop`).
  - Interview notes: `D:\interview prep\food-delivery-app-interview-notes` — branch **`main`**, a **SEPARATE repo outside the app working dir** → request directory access (`mcp__ccd_directory__request_directory`) before editing.
- **Verify before asserting** — read real files/logs, run real checks, never fabricate. The user values honest "I couldn't verify" over confident guesses.
- **Keep code and notes in sync** — when app code changes, update the matching interview note(s), and vice-versa.

## 2. Project snapshot (verified facts)
- **Stack:** Java 21, Spring Boot **3.4.2**, Spring Cloud **2024.0.2**, Angular 21. 6 backend microservices (`user`, `restaurant`, `food-catalogue`, `order`, `delivery`, `realtime`) + `api-gateway` + `discovery-server` (**Eureka — Compose-only, NOT deployed**) + 3 Angular apps (`food-delivery-ui`, `partner-app`, `delivery-app`).
- **Deployment (~$5/mo):** Render (10 services, free tier), MongoDB Atlas M0, one Hostinger VPS (`200.234.45.38`, infra at `/opt/food-delivery-infra/`; MySQL 1-server/4-DBs, Kafka KRaft **+ SASL_PLAINTEXT**, Redis). SSH read-only: `ssh -i ~/.ssh/hostinger_vps root@200.234.45.38`.
- **Deployment is now IMAGE-BASED (switched this session):** CI builds + Trivy-scans + pushes SHA-tagged images to GHCR → the `deploy-to-render` CI job fires each of the **10** services' Render **deploy hooks** → Render **pulls the exact image** (source = "Existing Image"). Active: `RENDER_IMAGE_DEPLOYS=true` repo variable + `RENDER_HOOK_*` secrets set. `discovery-server` is excluded (not deployed). Render no longer builds from source.
- **Observability:** OTLP → Grafana Cloud (region `ap-south-1`); trace context propagates across the Kafka hop.
- **Eureka OFF in prod** via `EUREKA_CLIENT_ENABLED=false`.
- **Key env:** secrets live in the Render **`food-delivery-env`** Environment Group (shared) + per-service for DB URLs; local dev reads a gitignored `.env` (from `.env.example`) + `docker-compose.yml`.

## 3. What this session accomplished (all committed + pushed)

**App repo** (recent commits: `8118105`, `09e3ad0`, `6169ffb`):
1. **OTLP logs fix** — added `config/ObservabilityConfig.java` to 7 services that **installs the OpenTelemetry Logback appender** (`OpenTelemetryAppender.install(...)`). Root cause: Spring Boot 3.4 does **not** auto-install it, so logs were silently never exported for weeks (traces worked, logs didn't). Env was already correct.
2. **Wake-up reduction** — `warm-worker/src/index.js` gained a `?services=` filter; the browse cold-start recovery (`food-delivery-ui` `data-store.service.ts` / `warm-up.service.ts`) now wakes only the 3 browse-path services and **pings once then polls** (was re-pinging all 7 every cycle). Note: Render health-checks every service every 5s (not configurable) — that's the bulk of `/actuator/health` traffic, NOT our code.
3. **CI / image-based deploys** (`.github/workflows/ci.yml`) — `mvn verify` retry with `-U` (transient Maven Central 5xx); the `deploy-to-render` job (dormant → **active**), which fires the 10 deploy hooks with `imgURL=…:<sha>`; guarded so a red pipeline never deploys, fails loud on partial deploy.
4. **Resilience4j timeouts + circuit breakers** (`order-service` + `food-catalogue-service`) — reactor-netty connect/response **timeouts** on the inter-service `WebClient`s (10s/30s, generous for free-tier cold starts, configurable via `INTER_SERVICE_{CONNECT,RESPONSE}_TIMEOUT_MS`); **`@CircuitBreaker`** on the 3 sync validation calls; trips on **transport failures/timeouts only** (`ignore-exceptions: WebClientResponseException`, so a 404 won't mis-trip it); `register-health-indicator: false` (so an open breaker can't flip `/actuator/health` DOWN → Render restart); `CallNotPermittedException`/`WebClientRequestException` → **503**. Added `spring-cloud-starter-circuitbreaker-resilience4j` (BOM-managed) **and `spring-boot-starter-aop`** (aspectjweaver — required or the annotation is a silent no-op). **Compiled clean + aspect verified; NOT runtime-tested.**
5. **`README.md`** — fully synced to current state (realtime/SSE, OTel observability, SASL Kafka, OAuth2 social sign-in, image-based deploys, Resilience4j); removed now-fixed "gaps"; corrected service/image counts; "exactly-once" → "at-least-once + idempotent inbox → effectively-once".

**Interview-notes repo** (branch `main`, all committed): heavy updates this session, including —
- `21-cicd.md` (big rewrite to image-based deploys + line-by-line ci.yml + Dependabot + SARIF deep-dive + Q&As), `20-deployment.md`, `24-configuration-and-startup.md` (where each env var lives), `25-observability.md` (where to view data in Grafana; the appender-install root cause; health-check-volume note), `19-realtime-sse.md` (driver-location short-polling, pub/sub fan-out scaling, Q8–Q11 incl. "can't store SSE connections in Redis"), `18-delivery-service.md` (geohash/dispatch model), `10-spring-security.md` + `18` (**corrected a wrong claim: an authenticated role denial is 403, NOT 401** — code-verified), `13-database-strategies.md` (Atlas 3-node replica set; Elasticsearch Q9), `14-design-patterns.md` (saga/compensation nuance), `16-kafka-event-driven.md` (VPS Kafka listener layout), `17-redis.md` (VPS Redis config), `09-inter-service-communication.md` (the new timeouts + circuit breaker), `03-eureka-service-discovery.md` (**Q7: why Eureka is disabled in prod**), `00-README.md` (a **"Future Improvements (parked)"** section + talking points).

## 4. Gotchas the next session must know
- **Cloudflare edge throttle (the "429 saga"):** the live app's **auth path** (`/user-api/.../auth/login`) returns **429 "Just a moment…"** to `curl` AND programmatic `fetch` (it's a JS bot challenge). To live-test the deployed app, use the **built-in browser** (`mcp__Claude_Browser__*`) from a **loaded app page** (navigate to `https://food-delivery-ui-n8c3.onrender.com` first — carries the Cloudflare clearance cookie), and **warm services first** (the warm-worker / `scripts/warm-up.ps1`). Free-tier services cold-start ~60–90s. Don't hammer — it digs the throttle deeper.
- **Resilience4j is compiled + aspect-verified but NOT runtime-tested** — watch the first deploy, or point a service at a dead URL to confirm the breaker opens.
- **Health status codes:** an authenticated-but-wrong-role request is **403** (not 401); 401 is only for missing/invalid auth. (The notes previously claimed 401 at the coarse gate — now corrected and code-verified.)
- Demo accounts (admin/owner/driver creds) are in `DEPLOYMENT_HANDOFF.md` "Demo accounts". Live URLs there too.

## 5. Open / next (follow-ups, not yet done)
- **`DEPLOYMENT_HANDOFF.md` (app repo) is stale** — its dated blocks + the live-URL/service descriptions predate this session (still says "auto-deploy on commit", source-built, etc.). Worth a fresh dated block syncing it to image-based deploys + this session's work. (This `SESSION-HANDOFF.md` is a candidate to fold in or delete after.)
- **GitHub social sign-in** end-to-end eyeball was still open from the original handoff (Google verified live; GitHub expected-identical but not eyeballed).
- Optionally **tune the Resilience4j timeouts/thresholds on Render** (env `INTER_SERVICE_*_TIMEOUT_MS`) after watching real behavior.

## 6. Future improvements (parked in notes `00-README.md` → "Future Improvements")
Geohash proximity-targeted driver offers (Redis GEO); full-text search (Meilisearch/Typesense/ES + Kafka indexer); compensating saga (`OrderCancelled` → cancel delivery — a real gap: cancelling an order doesn't cancel its delivery today); simplify coarse `SecurityConfig` role gates (de-dup vs `@PreAuthorize`); horizontally scale `realtime-service` (pub/sub fan-out — unique Kafka group or Redis Pub/Sub); security hardening (RS256/refresh/revocation/Vault); ops maturity (SASL_SSL, SLOs, K8s); container hardening; turn the Trivy gate blocking.

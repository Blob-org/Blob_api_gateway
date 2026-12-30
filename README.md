# Blob_api_gateway

The single address the Blob_storage frontend talks to. It routes each request to the right service by path prefix, so the browser never needs to know where auth_service or blob_storage run.

```
Browser ──/api/*──▶ blob_frontend (Next.js, :5173)
   │  forwards /api/* server side
   ▼
api_gateway (:8080)   rate limit, request ids, logging (+ CORS for direct callers)
   ├── /api/auth/*  ──▶ auth_service  (:4000)
   └── /api/blob/*  ──▶ blob_storage  (:3000)
Browser ──presigned link──▶ S3 (downloads go straight to S3)
```

The gateway only routes. Each service still checks access tokens itself, so a request that skips the gateway is no less protected.

## Requirements

- Bun v1.3 or newer
- auth_service and Blob_storage running (see their READMEs)

## Getting started

```bash
bun install
bun run dev   # http://localhost:8080, expects auth on :4000 and blob on :3000
```

### Environment

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `8080` | Port to listen on. |
| `AUTH_URL` | `http://localhost:4000` | Where `/api/auth/*` goes. |
| `BLOB_URL` | `http://localhost:3000` | Where `/api/blob/*` goes. |
| `CORS_ORIGIN` | `http://localhost:5173` | Browser frontend allowed to call the API with cookies. |
| `RATE_LIMIT` | `300` | Requests per minute per client IP. |
| `LOG_LEVEL` | `info` | `debug`, `info`, `warn` or `error`; lower levels are dropped. See [Logging](#logging). |
| `TRUST_PROXY` | `false` | Which connecting addresses may set the client IP with `X-Forwarded-For`. `true` trusts loopback and private addresses (127/8, 10/8, 172.16/12, 192.168/16, ::1, fc00::/7; not link-local or CGNAT), which covers blob_frontend's server in Compose (compose sets it). A comma-separated list of addresses and CIDR ranges, such as `10.0.1.15,172.18.0.0/16`, trusts only those; use it in production. From a trusted address the client IP is the last `X-Forwarded-For` entry; from anyone else the header is ignored and the connecting address is appended. A malformed value stops startup. |

### Run with Docker

Start the stacks in this order. auth_service's creates the shared `blob-storage` network, and the gateway reaches the others on it as `auth` and `blob`:

```bash
cd ../Blob_auth && docker compose up -d --build   # :4000
cd ../Blob_storage && docker compose up -d --build   # :3000, S3Mock on :9090
cd ../Blob_api_gateway && docker compose up -d --build   # :8080
cd ../Blob_frontend && docker compose up -d --build  # :5173, open this one
```

## What it does with a request

| Request | Result |
| --- | --- |
| `GET /health` | `200 { status: "ok" }`, not rate limited. |
| `/api/auth/<path>` | Forwarded to `AUTH_URL/<path>` with the same method, query, body and headers. |
| `/api/blob/<path>` | Forwarded to `BLOB_URL/<path>`. Uploads are streamed, not buffered. |
| `OPTIONS` on a routed path | `204` with CORS headers, answered by the gateway. |
| Anything else | `404 { error: "Not found", code: "not_found" }` |
| Over `RATE_LIMIT` | `429 { error: "Too many requests", code: "rate_limited" }` |
| Service unreachable | `502 { error: "Upstream unavailable", code: "upstream_unavailable" }`, details in the log. |

`error` is English text for people reading responses and logs; `code` is a stable identifier the frontend maps to text in the user's language. Codes never change meaning; new failure kinds get new codes.

On the way in it removes connection headers and sets:

- `X-Forwarded-For`: the last entry is always the real client. When the connecting address isn't a trusted proxy (see `TRUST_PROXY`), it is appended. When it is, the chain from blob_frontend (which already ends with the browser's address) is passed on unchanged. auth_service, which trusts the gateway's address, rate limits logins on that last entry.
- `X-Forwarded-Host`, `X-Forwarded-Proto`.
- `X-Request-Id`: kept if the client sent a valid one (`[A-Za-z0-9._-]`, 1–128 characters), otherwise a new UUID. It is also returned on every response (including 404, 429, 502 and preflights) and appears on every log line, so one request can be followed across services.

On the way out it passes the status, body and every `Set-Cookie` header through, and replaces any CORS headers from the services with its own (`Access-Control-Allow-Origin: CORS_ORIGIN`, `Allow-Credentials: true`).

The browser never calls the gateway directly: blob_frontend forwards `/api/*` from its own address, so auth_service's `SameSite=Strict` refresh cookie is first-party on whatever host the app is opened with. CORS here only matters for tools that call `:8080` directly.

`X-Forwarded-For` is only believed from a trusted address, so a client whose connection arrives from a public address can't choose its own rate-limit key. Docker's port publishing can make outside connections appear to come from the bridge's private address, which `true` trusts, so that alone isn't enough. In production, still don't expose the gateway's port, and set `TRUST_PROXY` to blob_frontend's addresses rather than `true`, so nothing else on the private network is trusted either.

```bash
curl -X POST localhost:8080/api/auth/register -H 'content-type: application/json' \
  -d '{"email":"me@example.com","password":"password123"}'
TOKEN=$(curl -s -c cookies.txt -X POST localhost:8080/api/auth/login -H 'content-type: application/json' \
  -d '{"email":"me@example.com","password":"password123"}' | jq -r .accessToken)
curl -H "Authorization: Bearer $TOKEN" -F file=@some.pdf localhost:8080/api/blob/upload
curl -H "Authorization: Bearer $TOKEN" localhost:8080/api/blob/files
```

## Logging

Every log line is one JSON object on stdout, in the same format as auth_service and Blob_storage:

```json
{"time":"2026-10-30T12:00:00.000Z","level":"info","service":"api_gateway","message":"request","requestId":"…","method":"GET","path":"/api/blob/files","status":200,"ms":12,"upstream":"blob","clientIp":"172.18.0.5"}
```

| Event | Level | Fields besides `time, level, service, message` |
| --- | --- | --- |
| `listening` | info | `port` |
| `request` (one per request) | info | `requestId, method, path, status, ms, upstream` (`auth` or `blob`, absent for `/health`, 404s), `clientIp` |
| `rate limited` | warn | `requestId, clientIp` |
| `upstream request failed` | error | `requestId, upstream, error` (the 502 is still returned) |

`LOG_LEVEL` (`debug`, `info`, `warn`, `error`; default `info`) drops lines below that level. `path` is the pathname only: query strings, the `Authorization` header, cookies, tokens and passwords are never logged. In Docker, compose keeps logs with the `json-file` driver, rotated at 10 MB, 3 files.

## Project layout

| Path | What it is |
| --- | --- |
| `src/app.ts` | `startGateway(options)`: reads config from options or env and starts `Bun.serve()`. |
| `src/proxy.ts` | `createGateway(config)`: routing table, forwarding, CORS, request ids, logging. |
| `src/log.ts` | `createLogger()`: JSON-line logger shared in shape with the other services. |
| `src/rateLimit.ts` | In-memory per-IP rate limiter. |
| `src/app.test.ts` | Tests against fake upstream servers: routing, headers, cookies, uploads, CORS, 404/502, rate limit, logs. |
| `.github/workflows/` | `ci.yml`, `release.yml`, and `pr-checks.yml` (labels, issue), `branch-name.yml`, `security.yml` and `static-analysis.yml`, which call the shared workflows in Blob_infra. |
| `Dockerfile`, `compose.yaml` | Container image and the local Docker stack. |

## Checks

| Command | What it does |
| --- | --- |
| `bun test` | Runs the tests. |
| `bun run typecheck` | `tsc --noEmit` |
| `bun run lint` / `lint:fix` | Biome |

Husky runs Biome on commit. On push, it checks the branch name and runs typecheck and tests. GitHub Actions runs all three on every push and PR.

**Security** (`.github/workflows/security.yml`, on every PR, on push to `main` and weekly):

| Job | What it checks |
| --- | --- |
| `secrets (gitleaks)` | No secrets anywhere in the git history. |
| `dependencies (bun audit)` | No known vulnerabilities of moderate severity or above in the dependencies. One dev-only advisory is ignored; the reason is in Blob_infra's `reusable-security.yml`. |
| `codeql (…)` | Static analysis of the TypeScript and of the workflow files. Findings appear under the repo's **Security → Code scanning**. Skipped (not failed) where code scanning isn't available. |
| `image (trivy)` | Builds the Docker image and fails on HIGH or CRITICAL vulnerabilities that have a fix, or on secrets baked into the image. |

Dependabot (`.github/dependabot.yml`) opens weekly update PRs for dependencies, the base image and the GitHub Actions. It skips releases younger than 14 days. Each release gets an SBOM (`sbom.cdx.json`, CycloneDX) listing everything in the image.

**Static analysis** (`.github/workflows/static-analysis.yml`, on every PR and on push to `main`): Semgrep's security rules, plus actionlint, shellcheck, hadolint and Trivy misconfiguration checks for whichever workflows, scripts and Dockerfiles the repo has. What each covers and how to accept a finding: [Blob_infra](https://github.com/Blob-org/Blob_infra#what-static-analysis-runs-where).

## PR rules

The branch-name, PR, security and static-analysis checks are shared: each workflow here calls its version in [Blob_infra](https://github.com/Blob-org/Blob_infra#shared-workflows) pinned by commit SHA (Dependabot proposes a new release on its weekly run once it is 14 days old), so a check is changed there, not here. In branch protection they are named `pr-checks / labels`, `pr-checks / issue` and `branch-name / branch-name`.

Same as auth_service: branches are named `<feat|fix|docs|chore>/<issue number>-short-slug`, and a PR needs a type label (`feature`, `enhancement`, `bug`, `documentation`) and a reference to an open issue. With Claude Code, "ship this" uses the `ship-pr` skill in `.claude/skills/`.

# Production readiness plan

Tracking issue: [#37](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/37) · Approved 2026-12-09

## Decisions

- **No AWS deployment for now.** The repo stays on GitHub. The goal is that a later move to AWS is easy, so there's no Terraform and no cloud infrastructure in this plan.
- **MinIO stays.** Switching to S3 later is a change to environment variables only (endpoint, region, path style).
- **Staging runs on a laptop** (32 GB RAM) as a production-like Docker Compose stack: production images, Traefik, multiple replicas, resource limits. Load tests target this stack.
- **Self-hosted, open-source observability:** Prometheus, Grafana, Loki, Alloy and Tempo, plus OpenTelemetry for traces. It runs only when you turn on its compose profile.
- **Error tracking:** the Sentry SDK, which does nothing until a DSN is set. GlitchTip, a lighter Sentry-compatible server, stands in for Sentry locally.
- **Product analytics:** `ANALYTICS_PROVIDER=posthog|console|noop`, the same pattern as `OTP_PROVIDER`.
  - Development defaults to `console`: events are logged and kept in an in-memory buffer you can inspect, with no external service needed.
  - Production defaults to `noop` when no PostHog key is set.
- **Generated Prisma clients are not tracked in git.** Each service regenerates them in `postinstall`.

## Phase 0: clean baseline (done, on `main`)

- All 8 services and the dashboard start with no warnings or errors, and `pnpm test` passes (26/26 tasks).
- Bug fixed: Postgres data never persisted. The TimescaleDB-HA image keeps its data in `/home/postgres/pgdata`, but the volume was mounted at `/var/lib/postgresql/data`, so the database was lost whenever the container was recreated.
- NATS consumers now read from the stream that owns their subject (the commit from the `fix/nats-consumer-stream-mismatch` branch), with coverage restored to 100%.
- Install and infra warnings cleared:
  - MinIO default credentials replaced
  - TimescaleDB worker limits raised
  - Redis cluster init made idempotent
  - pnpm config cleaned up
- Known host-only warning: Redis `vm.overcommit_memory`. It can't be fixed from inside a container; to fix it, run `sudo sysctl vm.overcommit_memory=1` on the host.

## Tickets

Every ticket is sized for one agent session and lists its blockers. Work on one ticket per new chat: `implement #<n>`.

| Phase               | #                                                                 | Ticket                                                | Est.   | Blocked by  |
| ------------------- | ----------------------------------------------------------------- | ----------------------------------------------------- | ------ | ----------- |
| 1 Deploy-ready code | [#38](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/38) | Prisma migrations + `migrate deploy`                  | 2–3h   | –           |
|                     | [#39](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/39) | Env validation, fail fast, complete `.env.example`    | 2h     | –           |
|                     | [#40](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/40) | Graceful shutdown + liveness/readiness                | 2–3h   | –           |
|                     | [#41](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/41) | Redis-backed gateway rate limiting                    | 1.5–2h | –           |
|                     | [#42](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/42) | Match loop crash recovery                             | 3–4h   | #40         |
| 2 Observability     | [#43](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/43) | Prometheus/Grafana/Loki/Alloy/Tempo compose profile   | 2h     | –           |
|                     | [#44](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/44) | OpenTelemetry: telemetry package + Elysia services    | 3h     | #43         |
|                     | [#45](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/45) | OpenTelemetry: Nest services + NATS spans             | 3h     | #44         |
|                     | [#46](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/46) | Grafana dashboards + alert rules                      | 2h     | #43         |
|                     | [#47](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/47) | Error tracking: backend + GlitchTip                   | 2–3h   | –           |
|                     | [#48](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/48) | Error tracking: dashboard + mobile                    | 2h     | #47         |
|                     | [#49](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/49) | Analytics adapter (PostHog / console / noop)          | 2–3h   | –           |
| 3 Laptop staging    | [#50](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/50) | Staging compose: production images, Traefik, replicas | 3–4h   | #38 #39 #40 |
|                     | [#51](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/51) | CI: build all Docker images                           | 1h     | #50         |
| 4 Load testing      | [#52](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/52) | Seed + k6 harness + smoke test                        | 2–3h   | #50         |
|                     | [#53](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/53) | Scenarios, thresholds, k6 Grafana dashboard           | 3h     | #52 #46     |
|                     | [#54](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/54) | Baseline run, bottlenecks, `docs/load-testing.md`     | 2–3h   | #53 #41 #42 |
| 5 Docs              | [#55](https://github.com/Mohamed-El-Sharqawy/ain-rider/issues/55) | AWS mapping, env reference, runbook                   | 1.5–2h | #50         |

**Total: roughly 35–45 hours of agent time** (Opus 5.5, medium effort), plus review of each PR.

**Tickets you can start in parallel now:** #38, #39, #40, #41, #43, #47, #49.

**Critical path:** #40 → #50 → #52 → #53 → #54.

## Rules for every ticket

- Use Graphify MCP (`Mohamed-El-Sharqawy/ain-rider`) for code navigation before grep.
- Follow `docs/agents/implementation.md`: one branch and one PR per ticket.
- The CI gates must pass: prettier on changed files, lint, typecheck, and 100% test coverage.
- The infra stack plus `pnpm dev` must still start with no new warnings.

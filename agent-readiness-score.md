# Agent Readiness Score — razorpay/ifsc

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-03_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /24 | 16.7% | Not Ready |
| Testing | 0 | /28 | 0.0% | Not Ready |
| CI/CD | 2 | /15 | 13.3% | Not Ready |
| **Aggregate** | **6** | **/67** | **9.0%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no argo-workflows E2E runs in last 7 days; excluded from denominator)`

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 20 failures — AGENTS.md and .agents/ both missing; no repo-skill structure |
| C2 | Codebase navigability | 4 | 4 | 100% — src/ contains only JSON data files, no source-heavy subdirs requiring AGENTS.md |
| C3 | Context freshness | 0 | 4 | No repo-skill docs found; freshness score 0/4 |
| T1 (UT) | Unit test coverage | 0 | 3 | No Sonar project found for ifsc (HTTP 404) |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | No Sonar SLIT project found |
| T1 (E2E) | E2E coverage | 0 | 5 | No Sonar E2E project found |
| T2 | API & gRPC contract docs | 0 | 5 | No REST spec (no swagger/openapi), no gRPC deps in go.mod |
| T3 | Devstack v2 readiness | 0 | 6 | Not in kube-manifests dev/; no helmfile in repo — no devstack support |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | No data from coralogix-nonprod (service not on devstack) |
| T4 (E2E SR) | E2E test success rate | N/A | — | No argo-workflows E2E runs in last 7 days |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/ directory; no agent skills wired to CI workflows |
| D2 | Deployment automation | 0 | 4 | Not found in spinacode (all 3 lookup passes returned no match) |
| D3 | CI speed & build hygiene | 2 | 3 | p50 ≈ 4 min (last 5 PRs); parallel matrix jobs (Go/Ruby/Node/PHP); no path filters, no docker build (library repo) |
| D4 | Take-it-live config | 0 | 1 | No take-it-live.yaml found |

## Summary

The `ifsc` repo is a **pure data/library repository** (IFSC bank code lookups shipped as multi-language SDKs) with essentially no agentic infrastructure in place. Its only scoring points come from C2 (the codebase happens to have no source-heavy subdirectories requiring AGENTS.md coverage) and D3 (the multi-language matrix CI runs fast at ~4 min p50). The Testing pillar scores 0 across the board — no Sonar project exists for any test type, no API contract specs, and no devstack support means devstack health signals are absent. The highest-leverage single fix is **bootstrapping the agent-ready plugin** (`AGENTS.md`, `.agents/skills/repo-skill/` structure, and CLAUDE.md), which would immediately unlock C1 (up to 6 pts) and C3 (up to 4 pts) and create the foundation for further improvements across all pillars.

---

*Cloned to `/tmp/agent-readiness-score-ifsc` — re-run after changes are pushed.*

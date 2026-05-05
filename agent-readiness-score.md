# Agent Readiness Score — razorpay/ifsc

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-05_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 29% | Not Ready |
| Testing | 1 | /27 | 4% | Not Ready |
| CI/CD | 2 | /12 | 17% | Not Ready |
| **Aggregate** | **7** | **/53** | **13%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E runs in last 7 days)`

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 20 failures; AGENTS.md + .agents/ both absent |
| C2 | Codebase navigability | 4 | 4 | No qualifying subdirs (≥15 src files); 100% coverage |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no Sonar project found |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — not onboarded to MCC |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — not onboarded to MCC |
| T2 | API & gRPC contract docs | 0 | 5 | No gRPC (no razorpay/rpc in go.mod), no swagger/openapi spec |
| T3 | Devstack v2 readiness | 1 | 5 | v1 helmfile present in repo; no dev/ifsc/ in kube-manifests |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: 0% — no data (not on devstack v2) |
| T4 (E2E SR) | E2E test success rate | N/A | — | E2E SR: N/A — no runs in 7d |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/ directory; no agent skills in CI |
| D2 | Deployment automation | 0 | 4 | spinacode: not found (no v3/ifsc or any match) |
| D3 | CI speed & build hygiene | 2 | 3 | p50: ~5–7min (parallel language matrix); no docker action (library repo) |
| D4 | Take-it-live config | 0 | 1 | take-it-live.yaml: absent |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (no surfaces detected), dashboard: no, alert: no |

## Summary

ifsc is a multi-language reference data library (IFSC bank codes) with a lean, fast CI matrix — it is not a typical microservice and lacks the standard service scaffolding expected by the agentic SDLC framework. The Context pillar's only credit comes from the small codebase requiring no large-subdir navigation docs; all other agent-readiness signals (AGENTS.md, repo-skill, CLAUDE.md, test coverage, devstack, spinacode, baseline monitoring) are absent. The Testing pillar is the weakest at 4% — there is no SonarQube UT project, no MCC onboarding for SLIT/E2E, and no API contract docs. The single highest-leverage fix is bootstrapping the agent context layer: adding AGENTS.md and a `.agents/skills/repo-skill/` package will immediately unlock C1 and provide agents with the domain knowledge needed to navigate this multi-language repo effectively.

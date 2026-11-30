# OpsPilot AI — copy-ready Codex prompts

Read the system design first. Paste one prompt at a time after the previous gate passes and the changes are reviewed. For a new branch, start from updated main after the preceding PR is merged. If the current worktree is dirty, preserve it and report; never discard changes. These prompts authorize local code implementation and offline tests, not external deployment, paid requests, commit or push.

## M0 — Foundation
Act as a principal full-stack/platform engineer. Read AGENTS.md and SYSTEM_DESIGN.md end to end. Inspect the new repository and environment, then implement M0 only (sections 03–05, 19–21). Choose verified compatible dependencies, lock them, create frontend/backend, PostgreSQL migration/runtime roles, worker skeleton, Compose core, liveness/readiness, bootstrap/check scripts, CI, and README. Confirm non-root containers, fresh startup and tests. Use offline mock defaults. Record commands, exit codes, versions, and PASS/FAIL/BLOCKED in docs/verification/M0.md. Stop for review; no commit, push, paid calls, or further milestone.

## M1 — Identity and tenant security
Implement M1 only (sections 06–07, 17, 21). Build registration/session refresh/logout, workspace invitations, membership roles, service registry/credentials, RLS, scoped DB roles, CSRF, rate limits and audit. Use two independent tenants and all roles, test cross-tenant access, refresh replay, revocation, pooled connection isolation, fresh migrations and UI. Run cumulative M1 gate and record actual results. No telemetry or AI beyond foundations; stop before commit/push.

## M2 — Observability and incidents
Implement M2 only (sections 08–09, 16–18, 22). Instrument disposable FastAPI/Redis demo with actual logs, OTel metrics/traces, Collector, Prometheus, Alertmanager, Grafana and Jaeger. Create authenticated ingest, rule-derived alert, deduped incident lifecycle and SSE with replay. Implement demo.ps1 scenarios and real signal verification; no fake successful alerts. Keep lab credentials internal. Test outages, correlation, duplicate events, tenant boundaries and reconnect. Run M2 gate, report observed benchmarks, stop.

## M3 — Knowledge and RAG
Implement M3 only (sections 10, 18, 22). Create versioned runbook upload, publication, local embeddings, Qdrant filtered retrieval, PostgreSQL FTS, RRF, stable citations and indexing failure handling. Pin model/license and obtain permission before downloads; fake embeddings for offline unit tests only. Seed six runbooks and 20 retrieval cases; evaluate actual Recall@5 separately. Verify isolation, archiving and malicious text handling. Run cumulative checks, record results and stop.

## M4 — LangGraph and MCP
Implement M4 only (sections 11–13, 16, 23). Real MCP Streamable HTTP client/server, typed read tools, scoped capabilities, strict budgets, specialist LangGraph nodes, PostgreSQL checkpoints, interrupt/resume, evidence validation and mocked provider. Add Gemini adapter with offline structured-output tests; local model adapter optional. Demonstrate actual MCP transport and durable graph pause/restart/resume. Do not enable execution or send live API calls. Test injection, missing evidence, schema failures and cancellation. Run M4 gate and stop.

## M5 — Gated remediation
Implement M5 only (sections 14–16, 23). Independent approval of exact digest-bound proposal, scoped executor for RESET_DEMO_FAULT only, fixed target registry, idempotent durable receipt, generation check, kill switch, fresh post-action metrics. Enable actions only in disposable authorized integration fixture; default disabled. Verify no action pre-approval, self-approval denied, stale/expired/revoked/tampered requests denied, duplicate delivery and crash reconcile, missing metrics inconclusive. Run M5 gate with real lab effect and evidence. Stop before commit/push.

## M6 — Product and demonstration
Implement M6 only (sections 15, 17–18, 24). Complete responsive UI, real status/evidence, role-aware approvals, knowledge/services/admin, reports and evaluation history shell. Implement full demo script, report PDF, Playwright two-user flow and rejection path. Do not auto-approve in normal demo. Review desktop/mobile and accessibility, verify PDF content and download authorization. Run cumulative M6 gate, document browser evidence and stop.

## M7 — Evaluation and release
Implement M7 only (sections 02, 24–25, 27–28). Build offline evaluation and retrieval suites, load tests, audit and hardening, scan dependencies/images/secrets, backup and isolated restore scripts, README and release runbook. Run complete local acceptance and record actual performance, counts and blockers. Keep strict security gate and mock default. Do not enable billing, deploy, suppress vulnerabilities, commit/push/merge or delete user data. Stop with explicit core-demo release verdict; separate live AI/K8s status.

## M8 — Optional local Kubernetes
Only after explicit approval and M7 acceptance, implement M8 (section 26). Add manifests, local secret generation, kind script, migration ordering, probes, resource limits, namespace isolation, and optionally read-only demo namespace diagnostics with tested RBAC. No cluster-admin, host access or production infrastructure. Validate manifests; if resources permit, actually deploy locally and run scenario. Do not claim runtime success if unable to run. Report exact commands and PASS/FAIL/BLOCKED. Stop; do not delete cluster or deploy cloud without separate approval.

## Optional live Gemini smoke test (separate authorization)
Use only after I confirm eligible free-tier quota, billing disabled and GEMINI_API_KEY privately configured. I explicitly authorize at most five total live synthetic Gemini calls including retries, only if I send this prompt after checking quota. Verify settings without printing secrets; use a current supported structured-output model; reject real logs/runbooks/PII; no paid fallback. Run a bounded investigation against synthetic evidence and validate citations, usage, latency, errors and budget. Do not trigger remediation. Record actual live PASS/FAIL/BLOCKED, restore mock mode unless I request otherwise. Do not commit/push.

## Review and publish (only after user approves)
Review diff and gate output. If explicitly authorized, stage reviewed non-secret files, commit with descriptive milestone message and push the current feature branch normally. Do not merge automatically. Return commit SHA, branch, PR link if one was created, CI status, outstanding risks, and next suggested milestone. If CI is pending or blocked say so. Never rewrite history or force push.

## Resume interrupted work
Read AGENTS.md, SYSTEM_DESIGN.md, CODEX_PROMPTS.md, current git status/diff and docs/verification. Determine the active milestone from actual files and evidence, preserve changes, continue only that milestone, rerun incomplete acceptance checks, report PASS/FAIL/BLOCKED, and stop for review. Do not mark unexecuted tests passed.

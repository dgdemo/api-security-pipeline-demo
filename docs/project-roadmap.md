# Project Roadmap

Last reviewed: 2026-09-07

This roadmap tracks incremental work for `api-security-pipeline-demo`
(Level 1) and lists Level 2 only as a future, unstarted item. Status here
reflects a planning conversation with Claude Code against the repository
state at the date above; re-verify against the actual repo before resuming
work.

## Completed

- [x] README: published "Level 1: Foundational API Security Lab" framing and
  an "API Security Learning Series" section referencing a planned Level 2.
  **Note:** this was published before the core Level 1 engineering gaps
  below were addressed, ahead of the preferred completion sequence. It is
  being kept as current published positioning rather than reverted, which
  means items 1 through 3 below should be treated as closing a gap between
  the published claim and the underlying evidence, not as optional polish.

## Level 1 Completion Backlog (prioritized)

### 1. Vulnerability regression test suite
**Definition of done:** a pytest suite under `tests/` asserts each of the 4
documented vulnerabilities is exploitable when `vulnerable=1` and blocked
under the corresponding fixed logic when `vulnerable=0`; the suite runs in CI
and fails the build on regression.
Learning: High. Interview: High. Portfolio: High. Effort: 2 to 3 hours.

### 2. Close the DAST coverage gap
**Definition of done:** the ZAP job (or a companion authz-focused scan/test
collection) runs with an authenticated multi-user context and demonstrably
flags at least one of the documented vulnerabilities or the SQL injection in
`User.get_user()`. The checked-in report shows meaningful findings rather
than the current 0 High/Medium result.
Learning: High. Interview: High. Portfolio: High. Effort: 2 to 3 hours.

### 3. Real AI-assisted triage prototype
**Definition of done:** a runnable script ingests at least one scanner's JSON
output (Semgrep or Bandit) and produces a human-readable summary via local
Ollama; example output is captured under `docs/ai-review-output/`;
`docs/ai-assisted-triage.md` is rewritten to describe the implementation
instead of the concept.
Learning: High. Interview: High. Portfolio: High. Effort: 2 to 3 hours.

### 4. OWASP API Security Top 10:2023 mapping
**Definition of done:** a table (README or `docs/owasp-mapping.md`) maps each
of the 4 vulnerabilities to its OWASP API Security Top 10:2023 ID with a
one-line rationale; any 2019-era terminology still in the README ("Excessive
Data Exposure") is annotated with its 2023 equivalent.
Learning: Medium. Interview: High. Portfolio: Medium. Effort: 30 to 45 minutes.

### 5. Remediation guide (before/after)
**Definition of done:** a doc shows, for each of the 4 vulnerabilities, the
vulnerable code, the already-present "fixed" (`vulnerable=0`) branch, and a
short explanation of why the fix closes the gap, cross-referenced to the
OWASP mapping in item 4.
Learning: Medium. Interview: High. Portfolio: High. Effort: 1 to 1.5 hours.

### 6. Lightweight threat model / SECURITY.md
**Definition of done:** a doc covers trust boundaries, a short data-flow
description, and a STRIDE pass over the 4 documented vulnerabilities.
Learning: Medium. Interview: High. Portfolio: High. Effort: 1.5 to 2 hours.

### 7. Dependency pinning + SBOM
**Definition of done:** `requirements.txt` fully pinned (including
`semgrep`, currently unpinned); CI produces and uploads an SBOM artifact
(e.g. `pip-audit --format=cyclonedx-json` or `syft`).
Learning: Medium. Interview: Medium. Portfolio: Medium. Effort: 45 minutes to 1 hour.

### 8. Rate limiting on `/login`
**Definition of done:** `flask-limiter` (or equivalent) applied to
`POST /users/v1/login`; a test proves repeated failed attempts are
throttled; documented against API4:2023 (Unrestricted Resource Consumption).
Learning: Medium. Interview: Medium. Portfolio: Medium. Effort: 1 to 1.5 hours.

### 9. README/CI status reconciliation
**Definition of done:** stale "SAST integration in progress" status line is
corrected to reflect Semgrep + CodeQL already running; Bandit's role is
clarified as local/manual, not CI; `dependabot.yml` is added, or the dead
`dependabot[bot]` actor-skip conditionals are removed from the workflows.
Learning: Low. Interview: Medium. Portfolio: Medium. Effort: 30 to 45 minutes.

### 10. CI/Actions hardening
**Definition of done:** GitHub Actions pinned to commit SHAs (at minimum
`semgrep-action`); each CI job verified to actually fail the build on real
findings rather than silently continuing on error.
Learning: Medium. Interview: Medium. Portfolio: Medium. Effort: 45 minutes to 1 hour.

## Level 2 and Beyond (Future, Not Started)

No code or repository exists yet for any of the following. Listed here only
to preserve the plan. Canonical descriptions for both repos in the series
(including Level 1's) live in `CLAUDE.md` under Portfolio Positioning; not
repeated here.

> **crapi-security-lab**
> Level 2: Advanced API Security Lab
> More realistic API scenarios focused on OWASP API Security Top 10 2023,
> authorization flaws, business logic, and multi-service security.

- Stand up a second repository, `crapi-security-lab`, using crAPI or a
  comparably realistic target, once the Level 1 Completion Backlog above is
  substantially done.
- Cross-link both repositories' READMEs once Level 2 exists.
- Write a connective narrative article ("Building an API Security Learning
  Series...") only after both repos have real, inspectable engineering
  behind them; do not publish before then.

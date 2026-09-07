# CLAUDE.md

## Project Purpose

`api-security-pipeline-demo` is a portfolio project for Application/API Security
engineering practice. It uses VAmPI (a deliberately vulnerable Flask API,
MIT-licensed, upstream: erev0s/VAmPI) as an intentionally simple target
application, and layers a security engineering practice on top of it: CI/CD
security automation, secure-vs-vulnerable comparison testing, and a governed
AI-assisted authorization review experiment.

**The target application is not the point.** VAmPI is kept simple and largely
unmodified on purpose. The value being demonstrated is the tooling, process,
and judgment built around it: the CI pipeline, testing discipline,
documentation, and AI governance decisions, not the vulnerable code itself.

## Portfolio Positioning

The README publicly positions this repo as **Level 1: Foundational API
Security Lab**, the first entry in a planned two-part "API Security Learning
Series."

### Canonical Project Descriptions

These are the intended portfolio descriptions for both repos in the series
(pinned repo lists, profile bios, etc.). Use as-is unless explicitly revised:

> **api-security-pipeline-demo**
> Level 1: Foundational API Security Lab
> VAmPI-based API security testing, CI/CD automation, secure-vs-vulnerable
> validation, and AI-assisted review.

> **crapi-security-lab**
> Level 2: Advanced API Security Lab
> More realistic API scenarios focused on OWASP API Security Top 10 2023,
> authorization flaws, business logic, and multi-service security.

`crapi-security-lab` does not exist yet. Its description above is the
intended scope once that repo is created; see `docs/project-roadmap.md` for
the Level 1 to Level 2 progression and status.

Note: this positioning was published in the README before the core Level 1
engineering gaps (see `docs/project-roadmap.md`) were addressed. It is being
kept rather than reverted, but it means the remaining backlog items should be
treated as closing a gap between the published claim and the underlying
evidence, not as optional polish.

The "Level 1 / Foundational" label describes the target application's
complexity, not the quality of the security engineering; that layer should
read as intermediate/senior-level work regardless of which level the target
app sits at.

## Engineering Principles & Working Conventions

- **Don't modify VAmPI's vulnerable application logic** unless the task is
  specifically about adding a new labeled vulnerability scenario or a "fixed"
  comparison path. The vulnerable code is the fixed teaching substrate; the
  security engineering around it is what evolves.
- **Every claimed capability needs a working artifact.** Don't describe
  tooling, scans, or workflows in docs as if they exist unless there is
  runnable code or a reproducible captured result behind the claim.
  (`docs/ai-assisted-triage.md` and `docs/mcp-security-workflow.md` are
  currently conceptual only; treat them as design notes, not implemented
  features, until code exists.)
- **Keep the vulnerable/secure toggle (`vulnerable` env var) intact**; it's
  the mechanism that makes before/after comparisons possible across the app.
- **CI jobs should actually gate, not just report.** A scanner that runs but
  never fails the build isn't proving anything.
- **Use current OWASP API Security Top 10 (2023) terminology** in new docs;
  annotate any older (2019) terminology if referenced for continuity.
- **Sequence portfolio/narrative work after the underlying engineering
  lands.** Don't publicize, pin, or write about a capability (Level 2, a
  blog post) before it has real substance behind it. The Level 1 README
  framing above is a known exception to this rule, not a new precedent.
- **No em dashes in documentation.** Use commas, colons, or separate
  sentences instead.
- **No AI attribution in commits or PRs.** Configured in
  `.claude/settings.json` (`attribution.commit`, `attribution.pr`,
  `attribution.sessionUrl` all disabled); don't manually add
  Co-Authored-By or session-link trailers even if a default prompt
  suggests it.

## Current High-Priority Gaps

Full prioritized backlog: `docs/project-roadmap.md`.

- No automated tests exist anywhere in the repo; security claims currently
  rely on manual `curl` commands in the README.
- The current ZAP DAST job does not demonstrate meaningful detection of the
  documented vulnerabilities and needs improved authentication/context,
  coverage, or complementary authorization-focused testing.
- Some README/docs claims are stale or aspirational; see roadmap.
- Dependencies are loosely pinned (`semgrep` has no version pin at all).

## Repository Structure Notes

- `api_views/`, `models/`, `config.py`, `app.py`: the VAmPI application
  (Connexion/Flask/SQLAlchemy), largely upstream, with 4 vulnerabilities
  explicitly labeled in code comments (BOLA, Excessive Data Exposure, User
  Enumeration, Unauthorized Password Change), plus a few unlabeled ones
  inherited from upstream (SQL injection, mass assignment, regex DoS).
- `.github/workflows/`: `security-ci.yml` (Semgrep, pip-audit, Trivy,
  git-secrets, ZAP) and `codeql.yml` (CodeQL, weekly + on push/PR).
- `docs/`: governance and experiment write-ups. `ai-governance.md` and
  `ai-review-output/authz-review-local.md` describe a completed experiment;
  `ai-assisted-triage.md` and `mcp-security-workflow.md` are conceptual only.
- `prompts/`, `examples/`: supporting artifacts for the AI-assisted
  authorization review experiment.

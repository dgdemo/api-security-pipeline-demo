# CLAUDE.md

## Project Purpose

`api-security-pipeline-demo` is an Application/API Security engineering lab.
It uses VAmPI (a deliberately vulnerable Flask API, MIT-licensed, upstream:
erev0s/VAmPI) as an intentionally simple target application, and layers a
security engineering practice on top of it: CI/CD security automation,
secure-vs-vulnerable comparison testing, and a governed AI-assisted
authorization review experiment.

**The target application is not the point.** VAmPI is kept simple and largely
unmodified on purpose. The value is the tooling, process, and judgment built
around it: the CI pipeline, testing discipline, documentation, and AI
governance decisions, not the vulnerable code itself.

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
- **No em dashes in documentation.** Use commas, colons, or separate
  sentences instead.
- **AI attribution in commits:** commits made by Claude Code include its
  default co-author trailer. Commits the maintainer makes directly do not.
  Don't add or strip trailers by hand to change this.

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

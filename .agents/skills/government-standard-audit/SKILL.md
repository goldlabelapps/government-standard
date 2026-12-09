---
name: government-standard-audit
description: >-
  Analyse a software codebase against the Government Standard (v1.1.0) and its
  domain verification profiles (Frontend, Backend, DevOps, Full-Stack) to
  produce an actionable, evidence-based conformance and gap-analysis report. Use
  when a user asks to audit, check, or evaluate a repository or application
  against the Government Standard.
---

# Government Standard Conformance Audit

Use this skill to evaluate any codebase against the Government Standard (`v1.1.0`) without requiring the user to manually cross-reference every control and verification profile against every line of code.

Every finding in your report must be backed by observed evidence (exact file paths, symbols, config values, or command output). Never assume conformance or invent file paths.

## 1. Locate the Standard Reference

Determine where the Government Standard documents live:

- **Drop-in `government-standard/` folder in the target repo root:** Read from `government-standard/standard/v1.1.0.md`, `government-standard/docs/conformance-checklist.md`, and `government-standard/docs/verification/*.md`. Audit the parent repository's codebase and exclude `government-standard/` itself from the target findings unless explicitly asked.
- **In this repository:** Read directly from `standard/v1.1.0.md`, `docs/conformance-checklist.md`, and `docs/verification/*.md`.
- **In an external project:** Ask the user for the local path to `government-standard` (or clone/reference it if permitted), or use the copy bundled with your skill/workspace.

## 2. Discover the Target Codebase

Inspect the target repository (read-only first) to determine:

1. **Application stack & surfaces:**
   - **Frontend:** HTML/CSS/JS, React/Next.js/Vue/Angular/Svelte, templates, `Content-Security-Policy` headers, accessibility patterns.
   - **Backend & API:** Server frameworks, database queries, auth/authorisation middleware, input validation, error handling.
   - **DevOps & Platform:** `Dockerfile`, CI/CD workflows (`.github/workflows/`), Terraform/IaC, lockfiles, dependency pinning.
   - **AI-assisted engineering config:** `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, `.agents/`, `.vscode/`, MCP configs.
2. **Applicable profiles to load:**
   - Always load [standard/v1.1.0.md](../../../standard/v1.1.0.md) (the 21 controls across `GOV`, `DATA`, `TOOL`, `ACCESS`, `EXEC`, `HUMAN`, `CODE`, `SUPPLY`, `LOG`, `INCIDENT`, `REVIEW`) and [docs/conformance-checklist.md](../../../docs/conformance-checklist.md).
   - Load matching domain verification profiles:
     - Frontend code present → [docs/verification/frontend.md](../../../docs/verification/frontend.md)
     - Backend/API code present → [docs/verification/backend.md](../../../docs/verification/backend.md)
     - Containers/CI/IaC present → [docs/verification/devops.md](../../../docs/verification/devops.md)
     - Multi-tier app → [docs/verification/fullstack.md](../../../docs/verification/fullstack.md)

## 3. Run Deterministic Checks (Where Available)

Run only safe, read-only, non-destructive checks relevant to the target:

- **If auditing a repo with the Government Standard harness:**
  - Run `./bin/gov-verify` (or `make verify`) for secret scanning (`C-07`), link integrity (`C-16`), and baseline conformance.
  - If a local or target web URL is provided and in scope, run `./bin/report <url>` to evaluate Accessibility & Semantics, Defensive Security & Transport, and Resilience & Progressive Enhancement.
- **If auditing an external codebase:**
  - Scan for hardcoded secrets, tokens, or `.env` files tracked in git.
  - Check whether lockfiles exist and are committed, and whether CI runs tests, linting, or security checks.
  - Run existing project test/lint/validation commands only if safe and appropriate in the environment.

Record the exact commands run and their observed results. If a check cannot run, mark it as unavailable rather than passing.

## 4. Evaluate Codebase Evidence

Systematically inspect the codebase against the applicable profiles and controls:

### Code & Architecture Checks (from Domain Profiles)
- **Frontend:** Semantic landmarks (`<header>`, `<main id="main-content">`, `<footer>`), skip link as first focusable element, sequential headings, explicit `<label for="...">`, 44×44 CSS px touch targets, visible `:focus-visible`, progressive enhancement (works without JS), strict CSP (`default-src 'self'`, no `unsafe-inline` / `unsafe-eval`), no unsafe `innerHTML` sinks.
- **Backend & API:** Parameterised queries (no string-interpolated SQL/NoSQL), object-level authorisation checks on every resource endpoint, schema validation on all inputs, no leaked stack traces or secrets in responses/logs.
- **DevOps & Supply Chain:** Non-root container users, pinned base images/dependencies, locked dependency manifests, least-privilege CI/CD permissions (`GITHUB_TOKEN` scoping), no secrets in workflow logs or build args.
- **AI Engineering Governance:** Presence of canonical agent instructions, secret exclusions, human review/CI gates that cannot be bypassed by agents, and absence of ambient credentials in agent-readable files.

### Control Classification
Classify every evaluated control or requirement as one of:
- **Conforming:** Implemented and verified by observed code, config, or command output.
- **Non-Conforming:** Concrete gap observed in the codebase (cite file path, line range, and exact issue).
- **Needs Human / Organisational Evidence:** Governance, approval, or incident-response controls (e.g., `GS-AI-GOV-01`, `GS-AI-GOV-02`, `GS-AI-HUM-02`, `GS-AI-INC-01`) that cannot be proven from source code alone.
- **Not Applicable:** Outside the target codebase's scope (state why).

## 5. Generate the Conformance Report

Save the structured conformance report as `AUDIT.md` in the root of the repository being audited (unless the user specifies a different path), and present a concise summary with a link to `AUDIT.md` in your reply. Keep `AUDIT.md` **concise, honest, believable, and accurate**: cite only observed files, config values, and command output, and never pad or inflate compliance. Include these sections:

1. **Executive Summary & First Next Step**
   - Target codebase, detected stack, standard version (`v1.1.0`), and audit date.
   - Overall readiness summary (counts of Conforming, Non-Conforming, Needs Organisational Evidence, and N/A).
   - **First thing to focus on (Next Step):** One concrete, highest-leverage action the team should take first, with exact file/command guidance.
   - Top 3–5 highest-impact blockers.
2. **Codebase Findings by Domain**
   - Grouped by Frontend, Backend/API, DevOps/Supply Chain, and AI Governance.
   - Each finding includes: **Severity** (Critical / High / Medium / Low), **Control / Profile Reference**, **Location** (`file:line`), **Observed Issue**, and **Recommended Fix**.
3. **Government Standard v1.1.0 Control Matrix**
   - Compact table mapping `GS-AI-*` controls to Status and Observed Evidence / Gap.
4. **Prioritised Remediation Plan**
   - **Immediate fixes** (secrets, injection, auth, CSP/XSS).
   - **Short-term engineering** (accessibility, progressive enhancement, CI gates, container hardening).
   - **Organisational evidence** (approvals, provider assessments, ownership records).
5. **Scope, Checks & Limitations**
   - Exact commands executed and their outcomes.
   - Explicit note that this report is an engineering gap analysis against an independent draft standard, not a formal accreditation or legal compliance sign-off.

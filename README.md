# Government Standard

![government standard: compliant](assets/government-standard-badge.svg)

> A free to use benchmark used to demonstrate baseline compliance to a high enough standard of coding to satify government


Government Standard is an independent, practical set of engineering and AI-governance guidelines. **If your software conforms to it, it meets a genuinely high standard** across security, accessibility, resilience, and controlled AI-assisted development.

The standard is an independent public release for review. It is not government-endorsed, an accreditation scheme, or a substitute for law, contracts, an organisation's security policies, or formal assurance.


## Check Your Codebase with AI (Start Here)

Checking conformance by hand would mean reading and understanding everything in this repository and tracing how every control applies to every single line of code in your codebase. For any real project, that is practically impossible.

Instead, **point an AI agent at this repository and your codebase** using the built-in [**`government-standard-audit`**](.agents/skills/government-standard-audit/SKILL.md) skill, and let it analyse your code and generate a concrete, evidence-backed conformance report.

### Option 1: Drop-In `government-standard/` Folder (Recommended)

Clone (or download and extract the ZIP, deleting `.git` if you only want a one-off check) into a folder named `government-standard` in the root of your repository:

```bash
git clone https://github.com/modern-techstack/government-standard.git government-standard
```

Open your repository in Antigravity (or another AI coding agent) and ask it to run the audit:

```text
Run a Government Standard audit on this repository and save the report to AUDIT.md.
```

The agent will inspect your codebase against `government-standard/` and save a concise, evidence-backed `AUDIT.md` in your repository root showing where the codebase complies, where it does not, and the single first thing to focus on as the next step.

### Option 2: Copy the Skill or Prompt Manually

If your tool does not auto-discover skills inside `government-standard/.agents/skills/`, copy [`.agents/skills/government-standard-audit/`](.agents/skills/government-standard-audit/SKILL.md) into your project's `.agents/skills/` directory, or point your LLM at `government-standard` and paste:

```text
Read standard/v1.1.0.md, docs/conformance-checklist.md, and the relevant profiles
in docs/verification/ (frontend, backend, devops, fullstack) from government-standard.
Inspect my codebase and produce an evidence-based conformance report listing:
1. Conforming controls with file/line evidence
2. Non-conforming gaps with severity and exact fixes
3. Controls requiring human/organisational evidence outside the code
```

For live or local web applications, you can also run the deterministic compliance reporter (`./bin/report <url>`) and verification harness (`./bin/gov-verify`) below.


## Developers

"Don't ask an organisation to trust your AI. Show them how you've constrained it"
_Wei Zang, Senior Agentic Engineer_

This repository provides an executable verification harness and accessible baseline template:

- **Universal verification CLI:** `./bin/gov-verify` scans for unprotected credentials and tokens (C-07), validates markdown link integrity (C-16), and evaluates repository conformance.
- **Standards compliance reporting engine:** `./bin/report <url>` evaluates any local or production web application against the standard across three core vectors (Accessibility & Semantics, Defensive Security & Transport, Resilience & Progressive Enhancement), saving an interactive HTML report to `reports/` and opening it in the default browser.
- **Git pre-commit gate:** `make setup` activates local hooks to prevent credentials or broken references from reaching commit history.
- **Accessible starter template:** [`template/`](template/) provides a WCAG 2.2 Level AA and semantic HTML5 starter layout.
- **Quickstart commands:**
  ```bash
  make setup                           # Activate git pre-commit security gates
  make verify                          # Execute full verification battery (secrets, links, conformance)
  make audit                           # Emit machine-readable JSON conformance telemetry
  make report URL=http://localhost:8081/ # Generate interactive standards compliance report
  ```

### Badges and Icons

You can display the Government Standard badge or icon in your own repository README, documentation, or website to show alignment with the standard. All badges and icons should link to `https://github.com/goldlabelapps/government-standard` (opening in a new tab where HTML is supported). Displaying a badge is a self-attested reference to the draft standard, not a formal certification or endorsement.

#### Compliance Badge

[![government standard: compliant](assets/government-standard-badge.svg)](https://github.com/goldlabelapps/government-standard)

**Markdown:**

```markdown
[![government standard: compliant](https://raw.githubusercontent.com/goldlabelapps/government-standard/main/assets/government-standard-badge.svg)](https://github.com/goldlabelapps/government-standard)
```

**HTML:**

```html
<a href="https://github.com/goldlabelapps/government-standard" target="_blank" rel="noopener noreferrer">
  <img src="https://raw.githubusercontent.com/goldlabelapps/government-standard/main/assets/government-standard-badge.svg" alt="government standard: compliant" />
</a>
```

#### Square Icon

<a href="https://github.com/goldlabelapps/government-standard" target="_blank" rel="noopener noreferrer">
  <img src="assets/governmanet-standard-icon.svg" alt="government standard icon" width="48" height="48" />
</a>

**Markdown:**

```markdown
[![government standard icon](https://raw.githubusercontent.com/goldlabelapps/government-standard/main/assets/governmanet-standard-icon.svg)](https://github.com/goldlabelapps/government-standard)
```

**HTML:**

```html
<a href="https://github.com/goldlabelapps/government-standard" target="_blank" rel="noopener noreferrer">
  <img src="https://raw.githubusercontent.com/goldlabelapps/government-standard/main/assets/governmanet-standard-icon.svg" alt="government standard icon" width="48" height="48" />
</a>
```

## Start Here

- [Standard v1.1.0](standard/v1.1.0.md): requirements, implementation guidance, and evidence expectations (previous: [v1.0.0](standard/v1.0.0.md), [v0.3.0](standard/v0.3.0.md), [v0.2.0](standard/v0.2.0.md), [v0.1.0](standard/v0.1.0.md)).
- [Documentation architecture](docs/architecture.md): how the standard is organised and intended to evolve.
- [Threat model and risk matrix](docs/threat-model.md): core attack vectors, failure modes, and control mapping.
- [Conformance checklist](docs/conformance-checklist.md): structured evaluation worksheet for the 21 controls.
- Domain verification profiles:
  - [Frontend verification](docs/verification/frontend.md): automated WCAG 2.2 AA and container testing battery.
  - [Backend & API verification](docs/verification/backend.md): SAST, injection defence, and object-level authorisation.
  - [DevOps & Platform verification](docs/verification/devops.md): IaC policy-as-code, container hardening, and supply-chain pinning.
  - [Full-stack verification](docs/verification/fullstack.md): boundary isolation, secret leak prevention, and end-to-end contracts.
- Platform execution profiles:
  - [Linux execution profile](docs/platforms/linux.md): disposable microVM and rootless container isolation guidance.
  - [macOS execution profile](docs/platforms/macos.md): a strict local reference profile and its limits.
  - [Windows execution profile](docs/platforms/windows.md): a strict Windows Sandbox profile and `.wsb` template.
- [AI agent instruction support](docs/agent-tool-support.md): verified instruction-file entry points and their limitations.
- [Contributing](CONTRIBUTING.md): how to comment on or propose changes.


## What It Covers

The draft addresses approval and oversight, model and provider governance, information handling, tool permissions, agent execution boundaries, human approval gates, code verification, software supply chain, audit records, incident response, and ongoing review.

It applies to AI used to perform or assist software engineering tasks, including chat-based assistants and agents able to access files, run commands, or use external tools. It governs AI use in the engineering process, not the lifecycle risks of AI systems deployed as product functionality.


## How to Use It

Organisations should identify the applicable version, assess each requirement against their own legal, contractual, classification, and security obligations, and retain evidence of implementation. Requirements in this standard do not authorise an activity that those obligations prohibit. A written exception to this draft cannot override them.

The standard uses **MUST** for a required control and **SHOULD** for a recommended control. The controls are proposals from this project, not requirements imposed by the frameworks cited in the standard.


## AI Agents Working in This Repository

[`AGENTS.md`](AGENTS.md) is the canonical contributor instruction file. [`CLAUDE.md`](CLAUDE.md), [`GEMINI.md`](GEMINI.md), and [Copilot repository instructions](.github/copilot-instructions.md) are discovery adapters for documented clients.

No set of files is readable or enforceable by every AI product. These instructions are not a security boundary: use sandboxing, least-privilege permissions, network controls, and human approvals to enforce restrictions.


## Principles

- **Control, don't assume trust:** constrain capabilities and verify observable behaviour.
- **Least privilege:** limit data, filesystem, terminal, network, and credential access to what is authorised.
- **Human accountability:** the responsible person remains accountable for AI-assisted work.
- **Evidence over assertion:** inspect changes and verify results independently of an agent's claims.
- **Data minimisation:** disclose only information authorised for the specific AI service and use.
- **Continuous review:** revisit controls as tools, models, threats, and organisational requirements change.


## Licence

Released under the [MIT Licence](LICENSE). Public sector baseline documentation and templates follow the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

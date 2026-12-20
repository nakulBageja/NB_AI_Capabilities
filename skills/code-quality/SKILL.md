---
name: code-quality
description: Enterprise code-quality standard for anyone writing code — application, infrastructure, pipeline, SQL or analysis code. Defines the reference standards, mandatory quality gates, coding, security, testing and change-hygiene rules. Use whenever writing, changing or reviewing code, or before handing work over.
---

# Code Quality Standard

Every change must meet this standard before it is handed over or merged. When a project has stricter rules, the stricter rule wins.

## Reference standards

| Area | Standard | What it means in practice |
|---|---|---|
| Product quality | **ISO/IEC 25010:2023** | Judge quality on: functional suitability, performance efficiency, compatibility, interaction capability, reliability, security, maintainability, flexibility, safety. |
| Secure development | **NIST SP 800-218 SSDF v1.1** | Security built into every stage: prepare, protect the code, produce well-secured software, respond to vulnerabilities. |
| Application security | **OWASP ASVS 5.0** (Level 2 by default) and **OWASP Top 10:2025** | Verifiable security requirements; Level 2 for anything handling personal or financial data. |
| Code review | **Google Engineering Practices** | Design, functionality, complexity, tests, naming, comments, style, consistency, documentation; never degrade code health. |
| Cloud architecture | **AWS Well-Architected Framework** | Operational excellence, security, reliability, performance efficiency, cost optimisation, sustainability. |
| Supply chain | **SLSA v1.2** | Builds from version control by a CI service, pinned dependencies, provenance where supported. |
| Service config | **The Twelve-Factor App** | Config in the environment, stateless processes, dev/prod parity, logs as event streams. |
| Style | Language guides + tooling | TypeScript: `strict` + ESLint + Prettier. Python: PEP 8 + Ruff (lint + format) + mypy (strict). SQL: SQLFluff. Shell: ShellCheck. |
| Versioning | **Conventional Commits**, **SemVer** | Readable history; version numbers that signal breaking changes. |

## Quality gates (mandatory)

All gates run in CI and locally before hand-off. A failing gate blocks the change.

| Gate | Requirement |
|---|---|
| Format | Formatter applied; no diff after running it |
| Lint | Zero errors and zero warnings (no blanket disables; any inline disable has a reason) |
| Types | Strict type-check passes; no `any` / untyped public functions without justification |
| Tests | All pass; ≥ 80% line coverage on changed code; every bug fix has a test that failed before the fix |
| Complexity | Cyclomatic complexity ≤ 10 per function; functions ≤ ~50 lines; no copy-pasted blocks |
| SAST | Static security analysis (e.g. Semgrep, CodeQL, Bandit) — zero high/critical findings |
| Dependencies | Vulnerability scan (e.g. npm audit, pip-audit, Dependabot, Inspector) — zero high/critical; lockfile committed |
| Secrets | Secret scan (e.g. gitleaks) clean |
| IaC | Infrastructure scan (e.g. cdk-nag, Checkov) clean, or each suppression justified in code |

**Exceptions:** if a gate cannot be met, list it in the hand-off with the reason, the risk, and the follow-up. Never skip silently.

## Code standards

- **Readable first.** Names say what a thing is or does; no abbreviations a newcomer wouldn't know. Code reads top-down.
- **Small units.** Functions do one thing; modules have one reason to change (SOLID). Depend on interfaces at boundaries.
- **Explicit errors.** Never swallow exceptions; handle or propagate with context. Fail fast on invalid state.
- **No dead code.** No commented-out code, unused imports, TODOs without an owner and issue.
- **Comments explain why,** not what. Public functions, APIs and modules have doc comments.
- **No magic values.** Named constants; configuration from the environment, not hard-coded.
- **Immutable by default;** pure functions where practical; side effects at the edges.
- **Structured logging** with correlation IDs; appropriate levels; never log secrets or personal data.
- **Consistency beats preference.** Follow the existing codebase's conventions.

## Secure coding checklist (ASVS L2 / Top 10)

- [ ] All input validated at the boundary against a schema (type, length, format, range); output encoded for its context
- [ ] Parameterised queries only; no string-built SQL, shell or file paths from user input
- [ ] Authentication required and authorisation checked server-side on every non-public operation (deny by default)
- [ ] Secrets only from a secrets manager; nothing in code, config files, logs or error messages
- [ ] TLS in transit; encryption at rest; standard crypto libraries only — never custom crypto
- [ ] Least-privilege permissions for every role, function and service
- [ ] Security-relevant events logged (sign-in, permission denied, admin actions) without sensitive data
- [ ] Errors shown to users are generic; details go to logs
- [ ] Dependencies from trusted registries, pinned, scanned; unused dependencies removed
- [ ] Safe defaults: private storage, closed ports, features off until configured

## Testing standard

- **Pyramid:** many fast unit tests; fewer integration tests at real boundaries (database, queues, external APIs); a few end-to-end tests for critical journeys.
- **Deterministic:** no reliance on wall-clock time, randomness, network or test order — inject them.
- **Meaningful:** assert behaviour and outcomes, not implementation details; cover edge cases and failure paths.
- **Readable:** Arrange-Act-Assert; test names describe the behaviour; builders/factories for test data.
- **Contracts:** contract or schema tests where one team's output is another team's input.

## Change hygiene

- Small, focused changes that a reviewer can understand in one sitting; one logical change per commit.
- Commit messages follow Conventional Commits (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`).
- **Self-review before hand-off** against the Google reviewer checklist: design, functionality, complexity, tests, naming, comments, style, consistency, documentation.
- Documentation (README, architecture document, runbooks) updated in the same change.
- Builds are reproducible from version control by CI; generate an SBOM where the pipeline supports it.

## Hand-off report

State: gates run and their results, coverage on changed code, any exceptions with reasons, and anything a reviewer should look at closely.

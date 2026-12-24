# NB AI Capabilities

Nakul Bageja's AI agents and skills for delivering full-stack projects for small and medium businesses — from the customer's problem, to an AWS-hosted MVP, through a free trial, to a paid product.

The repository holds **agents** (who does the work) and **skills** (how the work is done). The skills are written so they can be reused on any project; only the solution architect knows the engagement workflow and hands project details to the others.

## Contents

```
NB_AI_Capabilities/
├── agents/                       Agent definitions (Claude Code subagent format)
│   ├── solution-architect.md     Leads the engagement; writes the customer and design docs
│   ├── sde.md                    Builds the app: UI, API, auth, CI/CD, monitoring
│   ├── data-engineer.md          Builds the data layer: model, storage, pipelines, analytics tables
│   └── data-analyst.md           Turns the product's data into insights after launch
└── skills/
    ├── solution-architect/       Engagement workflow, BRD/TDD/MVP plan templates, feedback and offer
    ├── sde/                      Senior SDE craft and standards
    ├── data-engineer/            Senior data engineering craft and standards
    ├── data-analyst/             Senior analysis craft and reporting standards
    ├── code-quality/             Enterprise code-quality standard and mandatory quality gates (shared)
    └── architecture-doc/         Architecture document + ADR standard (shared)
```

## How the pieces fit

| Agent | Skills it loads | Can write code / use AWS? |
|---|---|---|
| solution-architect | solution-architect | No — documents in `docs/` only |
| sde | sde, code-quality, architecture-doc | Yes (dev account; prod only via pipeline with approval) |
| data-engineer | data-engineer, code-quality, architecture-doc | Yes (dev account; prod only via pipeline with approval) |
| data-analyst | data-analyst, code-quality (light), architecture-doc (light) | Read-only queries only |

- **Skills = craft.** The SDE, data engineer and data analyst skills say nothing about a specific project. They expect the task to tell them what to build, where inputs are, and where to write outputs — and ask if it doesn't.
- **Solution architect = workflow.** It is the only skill that knows the engagement stages and the `docs/` file layout, and it writes a brief for each engineer.
- **Shared standards.** `code-quality` and `architecture-doc` apply to every engineer who writes code.

## Engagement workflow

| Stage | What happens | Who | Output in the customer project |
|---|---|---|---|
| 1. Understand | Scope the problem, follow-up questions, MoSCoW feature list | Solution architect | `docs/BRD.md` (customer-facing, ready date only) |
| 2. Design | Technical design | Solution architect | `docs/TDD.md` (11 sections) |
| 3. Plan | MVP tasks, hours, ready date, success metrics, full-product cost | Solution architect | `docs/MVP_PLAN.md` |
| 4. Build | Data layer | Data engineer | `data/`, `infra/data/`, `backend/data_access/`, `docs/DATA_CATALOG.md`, `docs/architecture/data-platform.md` |
| 4. Build | App, API, auth, CI/CD, monitoring | SDE | `frontend/`, `backend/`, `infra/`, `docs/architecture/application.md` |
| 5. Trial | Customer uses the MVP (default 1 month) | Customer | — |
| 6. Insights & feedback | Weekly reports on success metrics; feedback log | Data analyst, solution architect | `docs/insights/`, `docs/architecture/analytics.md`, `docs/FEEDBACK.md` |
| 7. Offer | Trial results and full-product price | Solution architect | `docs/OFFER.md` |

NB review everything before it goes to the customer, answer the follow-up questions with the customer, and approve production deploys.

## Standards baked in

- **Code quality** (`skills/code-quality`): based on ISO/IEC 25010:2023, NIST SSDF (SP 800-218), OWASP ASVS 5.0 Level 2 and Top 10:2025, Google Engineering Practices, AWS Well-Architected, SLSA v1.2, Twelve-Factor. Mandatory gates: format, lint (zero warnings), strict types, tests with ≥80% coverage on changed code, complexity ≤10, SAST / dependency / secret / IaC scans with zero high or critical findings. Any unmet gate must be reported, never skipped.
- **Architecture documents** (`skills/architecture-doc`): one living doc per area using arc42 + C4 diagrams (Mermaid) + ADRs; updated in the same change as the code. The analyst uses a light version (metric definitions, sources, lineage).
- **Production safety** (in each engineer skill): dev first; prod only through the pipeline with approval; never delete production resources or disable backups, deletion protection or auth without explicit confirmation; unknown accounts are treated as production.
- **Default stack:** AWS serverless (Lambda, API Gateway, DynamoDB/RDS, S3, Cognito, CloudFront, CDK), used only when a project doesn't choose its own.

## Using it in a project

Claude Code discovers agents and skills only under a project's (or your user) `.claude/` folder. To use them in a customer project:

```bash
cd <customer-project>
mkdir -p .claude
NB="$(cd <path-to>/NB_AI_Capabilities && pwd)"   # absolute path
ln -sfn "$NB/agents" .claude/agents
ln -sfn "$NB/skills" .claude/skills
ls .claude/agents .claude/skills                  # should list the 4 agents and 6 skills
```

Notes:
- A relative symlink target is resolved from the link's own folder (`.claude/`), not from where you run `ln`. Use an absolute path as above, or a path relative to `.claude/` — e.g. if `NB_AI_Capabilities/` sits in the project root: `ln -sfn ../NB_AI_Capabilities/agents .claude/agents`.
- No trailing slash on the link name (`.claude/agents`, not `.claude/agents/`).
- `-sfn` replaces an existing (or broken) link instead of creating a link inside it.
- Restart Claude Code (or open a new session) after linking so it picks up the agents.

Then start with the solution architect, e.g. *"Use the solution-architect agent on `customer_user_stories/README.md`."* It will return follow-up questions first; send them to the customer and paste the answers back.

## Adding to this repo

- **New skill:** `skills/<name>/SKILL.md` with `name` and `description` frontmatter. Keep craft skills project-independent; put project/workflow detail in the solution architect's briefs.
- **New agent:** `agents/<name>.md` with `name`, `description`, `tools`, `skills` frontmatter and a short body. Add an agent only when the role or its permissions differ; otherwise add a skill to an existing agent.
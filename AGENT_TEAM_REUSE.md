# Reusing the agent team on another project

This guide explains how to take the agent team built for Price Checker, together with Zamolxe (Orchestrator), and run it on a different project.

- **First written by:** Loredan (Architect), 2026-11-17
- **Updated:** 2026-12-16, for the state of `main` after issue runs, path tiers, run control and issue #102
- **Audience:** a developer who knows Git, GitHub and Claude Code, and has not used BMAD

**Starting a new project? Use the template instead:** [fsd-multiagent/agent-team-template](https://github.com/fsd-multiagent/agent-team-template) holds the same factory with every Price Checker detail removed, plus `scripts/init_project.py` to fill in the project name and owner. Click "Use this template" and follow its README. This guide stays as the record of what the template was built from, and as the checklist for copying the factory into an existing repo.

Three routes exist:

| Route | Effort | When to use it |
|---|---|---|
| **A. Copy into a new repo** (this guide) | About half a day of setup, plus writing the new spec and rules | Works today. Later improvements here do not reach the copy |
| **B. The template repo** | Minutes: "Use this template", then `scripts/init_project.py` | Done (2026-12-16). Improvements here must be copied to the template by hand |
| **C. A reusable BMAD module** | More effort up front, with `bmad-module-builder` | Planned in `docs/automation-plan.md` §10. One update would reach every project |

## 1. What the team is

| Part | What it does | Where |
|---|---|---|
| The BMAD agents | Pompiliu (Analyst), Onofrei (PM), Safta (UX Designer), Loredan (Architect), Marghioala (Developer), Eufrosina (QA) | BMAD install (`.claude/skills/`, `_bmad/`), plus `_bmad/custom/*.toml` |
| The custom agents | Veronel (Security & Compliance), Pacala (DevOps), Filofteia (Code Reviewer), Aglaia (Knowledge Keeper) | `.claude/agents/*.md` |
| Zamolxe (Orchestrator) | Runs the stages, checks the gates, opens PRs, escalates, queues runs | `orchestrator/`, `sdlc/pipeline.yaml`, `sdlc/prompts/` |
| Guardrails | Block risky actions by agents (G1–G5) | `.claude/settings.json`, `.claude/hooks/guard.py` |
| Standards | The rules the agents follow and check, with IDs (C-, T-, S-, I-, D-) | `docs/standards/` |
| Decisions | Why the factory works the way it does | The orchestrator ADRs (section 2.1) and the orchestrator spine |
| CI | The required `ci` check on `main` | `.github/workflows/ci.yml` |

The project knowledge the agents read lives in three places:

| Layer | Where | Who writes it |
|---|---|---|
| Rules | `AGENTS.md` (`CLAUDE.md` only imports it), `docs/standards/`, sub-folder `CLAUDE.md` files | The owner; Aglaia (Knowledge Keeper) keeps them in step with the code |
| Decisions | `docs/adr/`, the architecture spines in `_bmad-output/planning-artifacts/architecture/` | Loredan (Architect), one ADR per decision (D-2) |
| Plans and run state | `_bmad-output/` (brief, PRD, UX, epics, `sprint-status.yaml`, `sdlc/runs/`) | The BMAD skills and the orchestrator |

## 2. What to copy, and what to change

### 2.1 Copy unchanged

| Path | Notes |
|---|---|
| `orchestrator/` | Code, tests and `uv.lock`. Do not copy `.venv/` or the caches. One project string to change: see section 2.2 |
| `sdlc/prompts/` except the ones listed in section 2.2 | Generic |
| `.claude/settings.json` | Deny rules and hook wiring |
| `.claude/hooks/test_guard.py` | Update it together with `guard.py` (section 2.2) |
| `.github/workflows/ci.yml` | Comments mention retailers and story 2.14. Keep the `orchestrator`, `secret-scan` and `vulnerability-scan` jobs and the aggregate `ci` job. Replace the `backend` and `web` jobs with the new product's jobs once its stack exists |
| `scripts/apply-persona-names.py` | Restores the agent names after a BMAD install or update |
| `docs/standards/README.md` | Generic |
| `docs/standards/review-findings.md`, `documentation.md` | Generic rules. One example path (`EvomagAdapter.java`) and D-3's "retailer" wording are Price Checker's; change them in passing |
| `docs/adr/0000-template.md` and the orchestrator ADRs: `0001`–`0005`, `0019`, `0021`–`0025` | The factory's decisions. Renumber them from `0001` in the new repo and keep the index in `docs/adr/README.md`, or keep the numbers and start the product's ADRs after the highest one. Do not copy the Price Checker product ADRs (`0006`–`0018`, `0020`, `0026`) |
| `_bmad-output/planning-artifacts/architecture/architecture-orchestrator-2026-11-16/` | The orchestrator spine: the design the code follows (AD-1 to AD-27) |
| `.gitignore` | Keep the lines for `.sdlc/`, `_bmad-output/sdlc/`, `temp/`, `.env*`, `*.tfstate*` and `*.tfvars` |

### 2.2 Copy, then rewrite for the new project

| Path | What to change |
|---|---|
| `docs/initial-spec.md` | **The main input.** Write the new product's spec, constraints first. Stage 1 starts from it |
| `AGENTS.md` | Project description, "Where things are", "Known pitfalls" (start empty) and the `sdlc-commands` block. Keep only the orchestrator's `tests` line until the product's code exists (step 12 in section 3). Keep it under about 200 lines; every agent reads it on every step |
| `CLAUDE.md` | One line: `@AGENTS.md` |
| `_bmad/custom/*.toml` (not `config.user.toml`, which is personal) | All 13 workflow overrides start with the same "Project context: price-checker is a POC…" line; replace it with one line about the new product. Also: `bmad-architecture.toml` (fixed stack and EAN resolution), `bmad-ux.toml` (price display rule), `bmad-build.toml` and `bmad-build-auto.toml` ("a retailer's approval status"). Keep `bmad-create-epics-and-stories.toml`'s rule about the yaml block under each story: the orchestrator parses it |
| `sdlc/pipeline.yaml` `settings` | **`owners`**: your GitHub login(s); issue runs refuse anyone else. `run_budget_usd` (no default; a missing value is a load error), `max_parallel`, `serial_paths` (files every story may touch, so stories that touch them run one at a time; Price Checker uses `api/openapi.yaml`), `default_model`, `default_effort`. Keep the path tiers (section 6) unless you know why to change them |
| `sdlc/pipeline.yaml` `agents` | The role roster. Keep it if you keep the team; a renamed agent is renamed here, in `AGENTS.md` and in `_bmad/custom/` |
| `sdlc/prompts/brief.md`, `ux.md`, `architecture.md` | Each names `price-checker` in its first line. Put the new product's name |
| `sdlc/prompts/dev.md` | Says "retailer domains" for `${story_sources}`. Call them the external systems the product may contact |
| `orchestrator/src/sdlc/core/sprint_status.py` | Line 45 sets `"project": "price-checker"`. Put the new name, then run the orchestrator tests |
| `docs/standards/coding.md` | Keep C-1–C-4, C-10 and C-11. Replace C-5–C-9, C-12 and the Java/React sections with the new product's rules, or mark them TBD for Loredan (Architect) at stage 4 |
| `docs/standards/testing.md` | Keep T-1, T-4–T-6 and T-8. Replace T-2, T-3 and T-7 |
| `docs/standards/security-compliance.md` | Keep S-9–S-13. Replace S-1–S-8 (retailer fetching) with the new product's rules for external systems, or remove them |
| `docs/standards/infrastructure.md` | It assumes one Azure VM. Rewrite it for the new target |
| `docs/source-register.md` | The external systems the product may contact, each with a `Status`. Only a human sets `Approved`. The orchestrator (`core/register_parser.py`) and the guard read any table with `Domain` and `Status` columns, so keep those two columns. Start it with no rows if the product contacts nothing external |
| `docs/compliance-register.md` | Start empty |
| `.claude/hooks/guard.py` | G1 (terraform), G2 (`main`) and G5 (the register and guard files) are generic. G3 names this project's VM. G4 and its messages speak of retailers and `fixtures/<retailer>/`. Change both, then run `python3 .claude/hooks/test_guard.py` |
| `.claude/agents/security-compliance-reviewer.md` | Its mission and checks are about retailers and S-1–S-13. Point them at the new S- rules and the new register |
| `.claude/agents/code-reviewer.md` | Checks 4–6 are about retailer adapters and fixtures. Point them at the new C- and T- rules |
| `.claude/agents/devops-release.md` | One row names the retailer kill-switch config. Replace it with the new product's runtime config |
| `.claude/agents/knowledge-keeper.md` | Two lines speak of retailers and their approval status. Say "external system" |
| `.claude/agents/*.md` (all four) | Each says "on the price-checker team". Put the new name |
| `.github/CODEOWNERS` | Replace `@aserban-dev` with your login. It takes effect only if "Require review from Code Owners" is on in the ruleset |
| `docs/automation-plan.md` | Optional. Copy it as the method description and replace the product decisions D1–D5 |

To find anything this table misses, search the copy for the old project once you have edited it:
`grep -rniE "price.?checker|retailer|evomag|cel\.ro|altex" --exclude-dir=.git --exclude-dir=node_modules .`

### 2.3 Do not copy

- `_bmad-output/` except the orchestrator spine. The brief, the specs, the stories and the run state belong to Price Checker.
- `backend/`, `web/`, `api/`, `config/`, `fixtures/`, `deploy/`, `infra/`: the product. Stage 4 and 6 agents write the new product's equivalents.
- `docs/archive/`, `temp/`.
- `.idea/`, `.DS_Store`, `__pycache__/`, `.venv/`, `node_modules/`.
- Any `.env*` or Terraform state file.

## 3. Step by step

You need: Git, Node.js 20 or later (24 if you keep the web stack), Python 3.12 and `uv`, Claude Code signed in with a Claude subscription, and `gh` signed in.

1. **Create the repo** on GitHub. Make it public, or use a paid plan: auto-merge and branch rules are not available for private repos on GitHub Free.
2. **Create the folder:** `mkdir my-app && cd my-app && git init`.
3. **Install BMAD:** `npx bmad-method install`. Pick the same modules as here (`core`, `bmm`, `tea`, `cis`, `bmb`) and the tool Claude Code. It creates `_bmad/` and `.claude/skills/`. To update BMAD later, run the installer again.
4. **Configure BMAD:** in `_bmad/config.toml` set your name, language, output folders and `project_knowledge` (we point it at `docs/`).
5. **Copy** the files in sections 2.1 and 2.2 from this repo.
6. **Restore the agent names:** `python3 scripts/apply-persona-names.py`. Run it after every BMAD install or update; `--check` reports only.
7. **Rewrite** the files in section 2.2, and write the new spec. Before the first run, try the planning skills by hand once (open Claude Code and run `/bmad-help`); it shows what each stage produces.
8. **Check the guardrails:** `python3 .claude/hooks/test_guard.py`.
9. **Check the orchestrator:**
   - `cd orchestrator && uv run pytest -q`
   - `uv run ruff check && uv run ruff format --check`
   - `uv run sdlc run --dry-run` (exit 0; prints every `claude -p` it would start)
10. **Push** the first commit yourself; the guard blocks agents from pushing to `main`.
11. **Set up the repo:**
    - Settings → General: turn on **Allow auto-merge**.
    - Settings → Branches → **Add branch ruleset**, targeting the default branch:
      - **Restrict deletions** and **Block force pushes** on
      - **Require a pull request**, with **0** required approvals
      - **Require status checks to pass**, with the `ci` check
      - **"Require branches to be up to date" off**
    - Create the labels `escalation`, `factory` and `owner-review` (`gh label create <name>`). The orchestrator uses them.
12. **Plan for the gate commands before any story merges.** The `tests` and `terraform_plan` gates run only what the `sdlc-commands` block in `AGENTS.md` lists, and only an owner PR can change that block (ADR 0004, ADR 0021, ADR 0023). The product's commands do not exist yet when the run starts, because the stack is chosen in stage 4. So `sdlc pause` the run after the planning PR (stage 5), add the product's build, test and lint commands to the block through your own PR, and only then `sdlc resume`.
    - Each command is split like a shell word list and run without a shell: no `cd`, `&&`, pipes or redirections. Use flags such as `npm --prefix web` or `gradlew -p backend` instead.
    - Add a command only once the code it runs is on `main`. For example, the web commands came after the web scaffold merged.
    - Price Checker learned this the hard way: its first stories merged while the gate ran only the orchestrator's tests (fixed by PRs #12 and #17).
13. **Check the Claude login:**
    - Keep "extra usage" credits off on the account, so a plan limit pauses the run instead of buying credits.
    - Remove any `ANTHROPIC_API_KEY` or other provider credential from the environment and from Claude settings files, or set `allow_api_key: true` on purpose (ADR 0005). The preflight refuses to start otherwise.
14. **Optional live check** (about $0.05 of usage): `cd orchestrator && SDLC_LIVE=1 uv run pytest -q -m live`.
15. **Start the run** in a separate terminal: `cd orchestrator && uv run sdlc run`. Watch it with `uv run sdlc status`.

## 4. Commands you will use

All from `orchestrator/`, with `uv run` in front.

| Command | What it does |
|---|---|
| `sdlc run` | The whole pipeline, stages 1–9, from the spec |
| `sdlc story <issue>` | Builds one new story written as a GitHub issue (see below) |
| `sdlc fix <issue>` | The same, for a bug fix |
| `sdlc status [<run-id>]` | Stages, scopes, rounds, budget, owner-review PRs, pause state |
| `sdlc pause [<run-id>]` | Graceful: no new step starts, running agent steps finish, the run ends `paused` |
| `sdlc stop [<run-id>]` | Immediate: running steps are interrupted and reset, the run ends `paused` |
| `sdlc resume <run-id>` | Continues a paused, escalated or `awaiting_owner` run |
| `sdlc usage [<run-id> \| --all] [--by agent\|stage\|model\|round\|run]` | Token use and estimated cost from the run state |

**One run at a time.** A second `run`, `story`, `fix` or `resume` is queued in `_bmad-output/sdlc/queue.jsonl` and starts when the current one ends normally. Exit codes: 0 passed, paused or queued; 1 internal error or refused; 2 escalated, blocked or `awaiting_owner`.

**A story from an issue.** The issue must be open, written by a login in `owners`, and hold one fenced `yaml` block:

````markdown
```yaml
depends_on: []                  # story keys that must be merged first
touches: [backend/src/main/]    # paths the story may change
sources: []                     # external domains it may contact; each must be Approved
acceptance:
  - The new endpoint returns 404 for an unknown id
```
````

Label the issue `factory` when the story changes the factory itself (`sdlc/`, `orchestrator/`, `.github/workflows/` and the like). Its PR is then labelled `owner-review` and waits for you.

## 5. Your role during a run

You act only at these points (`docs/automation-plan.md` §6):

| Point | What you do |
|---|---|
| Approving an external system | Set its `Status` to `Approved` in `docs/source-register.md`, in your own PR. Stories that use it wait until then. Approving one usually also needs its config entries in the same PR, or the build fails |
| Owner-review PRs | Agents may propose changes to protected files; each proposal is a PR labelled `owner-review` (search `is:open label:owner-review`). Review and merge or close it. A merged one queues `sdlc resume` automatically on the next command; a closed one escalates its story |
| Infrastructure | Run `terraform apply` yourself after stage 6. Agents only run `plan` |
| Escalations | Read the GitHub issue labelled `escalation`. It lists the verdicts and step logs. Fix the input (spec, story, config or register), then `sdlc resume <run-id>` |
| Budget | Raise `run_budget_usd` in `sdlc/pipeline.yaml` through your own PR when the run stops on it; a warning comes at 80% |

## 6. Path tiers: what agents may change

Set in `sdlc/pipeline.yaml` (AD-26, ADR 0022). Each entry is a path prefix or an exact file.

| Tier | Paths here | What happens to an agent's edit |
|---|---|---|
| `owner_only_paths` | `.claude/`, `.github/CODEOWNERS`, `docs/source-register.md` | Reverted before every commit, never proposed. A reviewer that changes one fails |
| `protected_paths` | `sdlc/`, `orchestrator/`, `_bmad/custom/`, `docs/standards/`, and the `sdlc-commands` block of `AGENTS.md` | Captured as a proposal (an `owner-review` PR on `proposal/<sha8>`), then reverted on the agent's branch |
| `review_paths` | `.github/workflows/` | Never pushed from a proposal; a learn branch's edit becomes an `owner-review` issue with the patch |

Everything else is ordinary product code: story PRs auto-merge when `ci` is green.

## 7. Keeping usage down

On a Claude subscription, the dollar amounts the orchestrator shows are estimates, not charges. The real limits are the plan's 5-hour and weekly windows (ADR 0005). A plan limit pauses the run until the window resets (`usage_limit_wait_min`, `usage_limit_max_wait_h`).

| Lever | Where |
|---|---|
| A cheaper model or lower effort for simple steps | `model` and `effort` per stage or per step, or `default_model` and `default_effort` (ADR 0025). Changing them does not block `sdlc resume` |
| A cap on turns per step | `max_turns` per stage or step |
| Fewer parallel stories, so one run does not use up a whole 5-hour window | `max_parallel` |
| A ceiling on one run | `run_budget_usd` |
| Short project instructions, and prompts that name only the files a step needs | `AGENTS.md`, `sdlc/prompts/` |

Price Checker's numbers, for planning: the first 27 of 32 stories took about $390 of estimated usage over several runs. Read-only reviewers on Sonnet returned empty verdicts, so they went back to the stage model (PR #95).

## 8. Pitfalls we hit

| Pitfall | What to do |
|---|---|
| Changing `sdlc/pipeline.yaml` steps while a run is unfinished | `sdlc resume` refuses a run whose pipeline changed since it started (model, effort and turn settings excepted). Finish or abandon runs before merging a pipeline change |
| Two parallel stories both writing ADR `0026` | The second PR conflicts and the story escalates. Issue #58 makes the orchestrator assign ADR numbers; until it lands, resolve the number by hand |
| A learn branch that no longer rebases onto `main` | It retries and then escalates. Issue #59 rebuilds it from `main`; until then, close its PR and resume |
| `gradlew --stop` or a broad `pkill` while a run is live | It kills the gate daemons inside the worktrees and fails the gate. Stop only processes you started |
| The guard reads every Bash command as text | A command or heredoc that merely mentions a blocked domain or command is denied. Write content with a file tool, or put code in a script file |
| Worktrees fill the disk | Each story gets one in `../<repo>-worktrees/` (200–550 MB with `node_modules`). Remove finished ones with `git worktree remove <path>`, then `git worktree prune`. Keep those of unfinished scopes |
| `npm install` on macOS drops optional lockfile entries | CI `npm ci` then fails. Check the lockfile after dependency changes |

## 9. Known limits

- **Open factory work:** issue #58 (ADR numbers), #59 (learn-branch rebuild), #60 (Azure OIDC for PR plans). A resume after a pipeline change (`--adopt-pipeline`) is not built.
- **Still to tune:** the usage-limit message patterns, which have been seen only a few times.
- **One stack assumed:** the infrastructure stage and standards assume one VM with Docker Compose and Terraform. Other targets need `docs/standards/infrastructure.md`, `.claude/agents/devops-release.md` and `sdlc/prompts/infra.md` rewritten.
- **No reusable module yet:** improvements made here must be copied to the template by hand (route C would fix that).

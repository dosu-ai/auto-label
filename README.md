# auto-label

An AI-powered auto-labeler that learns from your corrections, built with [GitHub Agentic Workflows](https://github.github.com/gh-aw/). It labels new issues and pull requests using your repository's existing labels. Every time a human fixes its labeling (removes a wrong label, adds a missed one), it records the correction and uses the most similar past corrections as few-shot examples on future predictions.

It is an open-source replication of [Dosu](https://dosu.dev)'s hosted auto-labelling, including its learning loop. Learning is in-context, not fine-tuning: corrections live as data on a branch in your own repository, and each repo learns independently from its own history.

**What it does**

- Labels new issues and PRs from your repository's existing label set (with descriptions)
- Prefers specific labels, prefers fewer labels, applies none when unsure
- Records human label corrections to a `memory/auto-label` git branch in your repo
- Only learns from corrections to items it labeled itself, and ignores bot label changes
- Never removes labels and never re-labels an item after opening; human labeling always wins
- Write volume is capped by compiled `safe-outputs` (`add-labels` → `max:`, default 5 per item)
- Also comes with a separate non-LLM workflow for size, LGTM, and auto-merge labels

## Table of contents

- [How the learning works](#how-the-learning-works)
- [How a run executes](#how-a-run-executes)
- [Repository layout](#repository-layout)
- [Installation](#installation)
- [Migrating from Dosu's auto-labelling](#migrating-from-dosus-auto-labelling)
- [Size, LGTM, and auto-merge labels (optional companion)](#size-lgtm-and-auto-merge-labels-optional-companion)
- [Customization](#customization)
- [Security notes](#security-notes)
- [Tips](#tips)
- [Uninstall](#uninstall)
- [Additional Resources](#additional-resources)
- [License](#license)

## How the learning works

One workflow, two modes, selected by the triggering event:

1. **Labeling mode** (issue/PR `opened`): the agent reads the item (title, body, and for PRs the changed files + a diff summary), builds a table of your repo's selectable labels (the `allowed:`/`blocked:` policy in frontmatter), pulls the most similar past corrections as few-shot examples, predicts, self-checks to prune redundant labels, and applies the result via the `add-labels` safe output. It records what it applied in `predictions.jsonl`.
2. **Feedback mode** (issue/PR `labeled`/`unlabeled` by a human): if the item is one the workflow previously labeled, the agent snapshots the item's *current* labels (removed labels are gone, added labels are present, kept labels are reinforced) and upserts that as the ground-truth entry in `feedback-issue.jsonl` or `feedback-pull_request.jsonl`.

Example retrieval scales in two regimes: stores of ≤30 corrections are read whole, and past that a deterministic BM25 prefilter (a `pre-agent-steps:` script, zero model cost) ranks the entire store against the new item and hands the agent the top 25 candidates to rerank. Up to 15 are used per prediction, so prompt tokens stay capped no matter how large the store grows.

All state lives on a `memory/auto-label` branch in your repository (managed by gh-aw's [repo-memory](https://github.github.com/gh-aw/reference/repo-memory/)): per-repo by construction, and you can edit it by hand or reset it by deleting the branch.

Two details from GitHub Actions:

- Labels applied by the workflow itself (via the default `GITHUB_TOKEN`) don't trigger new workflow runs, so the bot never learns from its own actions.
- Runs are concurrency-grouped per issue/PR number, so rapid label changes collapse into the latest run. Adding five labels at once ends as a single snapshot of all five.

## How a run executes

The compiled `auto-label.lock.yml` is a six-job pipeline built around one invariant: **the AI never holds a write token**.

| Job | Role |
| --- | --- |
| `activation` | Gate + prompt factory: role/fork checks, token-spend guardrail, renders the prompt |
| `agent` | The AI, read-only: BM25 prefilter, then Claude with read-only GitHub tools inside a network firewall. "Applying a label" just writes a request to an outputs file |
| `detection` | An independent second model pass (no tools, never sees the original prompt) that scans the agent's output for prompt injection or malicious content |
| `safe_outputs` | The only job with `issues: write`: validates requests against the compiled caps/allowlists and executes the label API calls — only if `detection` passed |
| `push_repo_memory` | The only job with `contents: write`: validates size/extension limits and commits the memory files to `memory/auto-label` |
| `conclusion` | Assembles the run summary (the "agentic conversation" view) |

On pull requests the jobs appear in the PR checks UI. Don't make them required; an API hiccup shouldn't block merges. There is deliberately no `synchronize` trigger: a PR is labeled at open (and again when a draft is marked ready for review), but pushing commits doesn't burn runs. No-op runs are logged in the run summary, not reported as issues.

## Repository layout

This repository keeps two copies of the Agentic Workflow markdown:

| Location | Role |
| --- | --- |
| `workflows/` | **Distribution** — the template for others to copy, please install from this. |
| `.github/workflows/` | **Runs in this repo** — where it should be for GitHub Actions, contains `auto-label.lock.yml` compiled from `gh aw compile`, and used for testing. |

The two `auto-label.md` files should stay in sync; when `.github/workflows/` is modified, the distribution copy should be updated.

## Installation

**Prerequisites**: [GitHub Actions](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository) enabled, [GitHub CLI](https://cli.github.com/) 2.0+, and an AI account ([Copilot](https://github.com/features/copilot), [Claude](https://www.anthropic.com/), or [Codex](https://openai.com/api/)).

**Repository secret** ([engine auth](https://github.github.com/gh-aw/reference/auth/)) — repo **Settings → Secrets and variables → Actions**:

| Engine  | Secret               |
| ------- | -------------------- |
| Copilot | `COPILOT_GITHUB_TOKEN` |
| Claude  | `ANTHROPIC_API_KEY`  |
| Codex   | `OPENAI_API_KEY`     |

The workflow defaults to Claude Haiku (`engine: id: claude, model: haiku`), so use `ANTHROPIC_API_KEY` unless you change the engine and recompile.

### Option A: hand it to a coding agent (recommended)

Paste this prompt into a coding agent with shell and `gh` CLI access (Claude Code, Copilot, Codex, or similar). It follows [`agentic-installation.md`](agentic-installation.md), which handles prerequisites, install, compile, and a smoke test. **Customize the settings block first** (those shown are examples; delete any line to keep its default):

```
Install auto-label into this repository by following
https://raw.githubusercontent.com/dosu-ai/auto-label/main/agentic-installation.md

My settings:
- selected labels: all repository labels except `wontfix` and `duplicate`
- guidelines: "Prefer area/* labels; only use `question` when no other label fits."
- size labels: enabled
- LGTM label: enabled
- auto-merge label: disabled

Use the Claude engine. Install non-interactively, apply my settings, then stop before
committing so I can review — and remind me to add the ANTHROPIC_API_KEY secret.
```

### Option B: add-wizard

Run from a clone of the repository where you want the bot (you need write access):

```bash
gh auth login
gh extension install github/gh-aw
# sets the secret, adds the workflow, opens a PR; add --skip-secret to set it via the UI instead
gh aw add-wizard dosu-ai/auto-label/auto-label
git pull
```

### Option C: manual setup

```bash
gh auth login
gh extension install github/gh-aw
# add your engine secret in repo Settings → Secrets and variables → Actions, then:
mkdir -p .github/workflows
curl -fsSL -o .github/workflows/auto-label.md \
  https://raw.githubusercontent.com/dosu-ai/auto-label/main/workflows/auto-label.md
gh aw compile auto-label
git add .github/ .gitattributes
git commit -m "Add auto-label workflow"
git push
```

**Run**: the workflow reacts to events, with no schedule. Open an issue or PR and it labels it. Smoke-test with a throwaway issue, correct its labels by hand, and watch the correction land on the `memory/auto-label` branch.

## Migrating from Dosu's auto-labelling

The install guide doubles as the migration guide: give a coding agent the same [`agentic-installation.md`](agentic-installation.md) prompt plus your Dosu settings, and it maps them onto the workflow config. **Replace the values with your own** (those shown are examples):

```
Migrate this repository from Dosu's hosted auto-labelling to auto-label by following
https://raw.githubusercontent.com/dosu-ai/auto-label/main/agentic-installation.md

Carry over my existing Dosu auto-label settings so behavior stays the same. My settings:
- selected labels: all repository labels except `wontfix` and `duplicate`
- guidelines: "Prefer area/* labels; only use `question` when no other label fits."
- size labels: enabled
- LGTM label: enabled
- auto-merge label: disabled

Use the Claude engine. Install non-interactively, map my settings, then stop before
committing so I can review — and remind me to add the ANTHROPIC_API_KEY secret and turn
off Dosu's auto-labelling for this repo.
```

To migrate by hand, follow [`agentic-installation.md`](agentic-installation.md) directly. Afterward, turn off Dosu's auto-labelling so the two systems don't label the same items: in [app.dosu.dev](https://app.dosu.dev) open **Agents**, select the repo's GitHub Agent, and disable **Auto-Label Issues** and **Auto-Label Pull Requests** (deselecting every allowed label is equivalent; this also stops Dosu's correction capture). If you used Dosu's **Add Size Labels** or **Add LGTM Label**, you can also install the [companion workflow](#size-lgtm-and-auto-merge-labels-optional-companion) as their replacement. See [Dosu's auto-labeling docs](https://app.dosu.dev/documents/19023667-75d8-48b4-ae7c-dff60fdb7219).

| Concept | auto-label |
| --- | --- |
| Model | Claude Haiku (default; engine configurable) |
| Label set | `allowed:`/`blocked:` glob lists in frontmatter — default `allowed: ["*"]` (all repo labels except the blocked list); replace `"*"` with an explicit list for allowlist mode |
| Labeling guidelines | `<repository_guidelines>` block in the markdown body |
| Correction storage | JSONL on the `memory/auto-label` branch, upserted by item URL |
| Example retrieval | ≤30 corrections: raw store; larger: BM25 prefilter → top 25 → agent selects up to 15 |
| "Bot was active here" check | `predictions.jsonl` lookup on the memory branch |
| Learning scope | Per repository (structural — the branch lives in the repo) |

Feedback history is not exported from Dosu; the workflow starts learning fresh from its first correction.

## Size, LGTM, and auto-merge labels (optional companion)

**Size labels** (`size:XS`–`size:XXL` by diff size), an **LGTM label** (applied on approval by a reviewer with write access), and an **auto-merge label** (mirrors whether GitHub auto-merge or the merge queue is armed on the PR) are pure functions of PR metadata, so this repo ships them as a plain (non-agentic) Actions workflow, [`workflows/pr-labels.yml`](workflows/pr-labels.yml). It needs no AI engine or secrets and finishes in seconds. Install by copying the file (there is no compile step):

```bash
curl -fsSL -o .github/workflows/pr-labels.yml \
  https://raw.githubusercontent.com/dosu-ai/auto-label/main/workflows/pr-labels.yml
git add .github/workflows/pr-labels.yml
git commit -m "Add PR labels companion workflow"
git push
```

Toggles live in the `env:` block at the top of the file: `SIZE_LABELS` / `LGTM_LABEL` / `AUTO_MERGE_LABEL` per feature, plus size thresholds, label names, and the excluded-file globs (lockfiles and generated code don't count toward size). Size labels recompute on every push and swap rather than stack; fork PRs are covered via `pull_request_target`, which is safe here only because the workflow never checks out or executes PR code; keep it that way if you edit it. LGTM reconciles from the full review state, so it's removed again if the qualifying approval is dismissed, and the auto-merge label reconciles from the PR's current auto-merge state, so a missed event self-heals on the next. The main workflow's `blocked:` defaults include `size:*`, `*lgtm*`, and `*auto-merge*` so mechanical labels are never applied by the learner or treated as corrections — keep those entries if you run this companion or any similar bot.

## Customization

- **Frontmatter** (requires `gh aw compile` after changes): engine and model (e.g. `engine: copilot`; `engine: { id: claude, model: haiku }`; `engine: codex`), `safe-outputs` → `add-labels` → `max:`, fork-PR opt-in (`forks:`), repo-memory size limits
- **Markdown body** (takes effect next run, no recompile): `## Configuration` — `max-examples`, `retrieval-window`, `max-example-length`, storage caps — and the `<repository_guidelines>` block for free-text labeling guidance
- **BM25 prefilter tuning:** `MIN_STORE` (31) and `TOP_K` (25) live in the `pre-agent-steps:` script in frontmatter; delete that block to disable prefiltering (the agent falls back to the newest `retrieval-window` entries)
- **Edit-grace delay:** `GRACE_ISSUES_SECONDS` (120) and `GRACE_PRS_SECONDS` (0) in the frontmatter's Edit-grace step — newly opened items aren't labeled until they're at least that old, so authors always get the full window (measured from open) to finish post-submit edits. Pipeline setup (~40s of queue + startup) runs concurrently and only shortens how long the step actually sleeps, not the author's window. Set to `"0"` if issue templates make descriptions complete at open
- **Label policy** (frontmatter, recompile after changes): `allowed:` and `blocked:` under `safe-outputs` → `add-labels` are the single source of truth, enforced by the safe-outputs job and read by the agent to build its candidate table. Both are case-insensitive globs; `blocked` wins. Two modes: keep `allowed: ["*"]` for "every repo label except the blocked list", or set an explicit list (`[bug, "area/*", ...]`) for allowlist mode
- **Reset learning:** delete the `memory/auto-label` branch
- **Opt out of learning entirely:** remove `repo-memory:` from `tools:` and change both trigger `types:` to `[opened]`, then recompile. The result is a stateless labeler: nothing about your issues is stored, and label changes no longer trigger runs
- **Rename the workflow:** rename the markdown file in `.github/workflows/`, recompile, drop the old `.lock.yml`
- **Edit with a coding agent:** point it at https://raw.githubusercontent.com/github/gh-aw/main/create.md as the base spec and `auto-label.md` as the file to update

## Security notes

- The agent runs read-only; writes go through gh-aw's sanitized [safe outputs](https://github.github.com/gh-aw/reference/safe-outputs/) and are additionally gated by the independent `detection` model pass. Worst-case prompt injection from an issue body is a wrong label (capped at `max:`), not code execution or comment spam.
- The `blocked:` except-list is enforced at infrastructure level: even a fully prompt-injected agent cannot apply a blocked label. In wildcard mode (`allowed: ["*"]`), a hallucinated label would still be auto-created (the prompt forbids inventing labels and detection audits the output); an explicit `allowed:` list makes invention impossible.
- PRs from forks are skipped by default (a gh-aw guard). Opt in with `forks: ["*"]` and recompile — see [fork support](https://github.github.com/gh-aw/reference/fork-support/) for the tradeoffs.
- `roles: all` is required so issues opened by any user get labeled; label-change events still effectively require triage access.
- Branch writes use ordinary per-job `GITHUB_TOKEN` grants (`contents: write` only on `push_repo_memory`). Protection rules scoped to `main` are unaffected, but a rule matching `memory/auto-label` (e.g. an all-branches ruleset requiring PRs or signed commits) rejects the memory push and turns runs red; exclude `memory/**` from the ruleset or grant the Actions integration bypass. Force-push blocking at any scope is fine; the workflow never force-pushes.

## Tips

- **Billing**: usage is charged to your engine secret. Every new issue/PR and human label change triggers a run; in testing each run cost ~$0.10 with Haiku (including the detection pass). Tokens are capped: a populated store adds up to ~15k prompt tokens per labeling run (25 candidates × 2,000 chars of JSON-wrapped issue text), and the BM25 prefilter stops it growing beyond that no matter how large the store gets. The per-run token count is model-independent, so on a pricier engine the same overhead costs proportionally more. Inspect runs via **Actions** → run → agent summary, or `gh aw logs` / `gh aw audit`.
- **Inspect the learning**: the store is ordinary files on the `memory/auto-label` branch (branch dropdown, or `git fetch origin memory/auto-label && git show FETCH_HEAD:feedback-issue.jsonl`); each entry is a commit named after the run that wrote it. When the BM25 prefilter ran, its ranked candidates are in the run's `agent` artifact.

## Uninstall

Delete `.github/workflows/auto-label.md` and `.github/workflows/auto-label.lock.yml` (and `pr-labels.yml` if you installed the companion), commit, and optionally delete the `memory/auto-label` branch to remove the learned corrections.

## Additional Resources

- [GitHub Agentic Workflows — Quick Start](https://github.github.com/gh-aw/setup/quick-start/)
- [Repo Memory Reference](https://github.github.com/gh-aw/reference/repo-memory/)
- [Safe Outputs Reference](https://github.github.com/gh-aw/reference/safe-outputs/)
- [Engine & Auth Setup](https://github.github.com/gh-aw/reference/engines/)
- [better-stale-bot](https://github.com/dosu-ai/better-stale-bot) — sibling project, an AI stale-issue bot built the same way

## License

Apache License 2.0 — see [LICENSE](LICENSE).

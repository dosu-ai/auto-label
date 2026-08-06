# auto-label

An AI-powered auto-labeler that learns from your corrections, built with [GitHub Agentic Workflows](https://github.github.com/gh-aw/). It labels new issues and pull requests using your repository's existing labels — and every time a human fixes its labeling (removes a wrong label, adds a missed one), it records the correction and uses the most similar past corrections as few-shot examples on future predictions.

It is an open-source replication of [Dosu](https://dosu.dev)'s hosted auto-labelling, including its learning loop. Learning is in-context, not fine-tuning: corrections live as data on a branch in your own repository, and each repo learns independently from its own history.

**What it does**

- Labels new issues and PRs from your repository's existing label set (with descriptions)
- Prefers specific labels, prefers fewer labels, applies none when unsure
- Records human label corrections to a `memory/auto-label` git branch in your repo
- Uses up to 15 corrections as few-shot examples per prediction — the whole store during cold start, and once the store outgrows ~30 entries, a BM25 prefilter script ranks all of it and hands the agent the top 25 candidates
- Only learns from corrections to items it labeled itself, and ignores bot label changes
- Write volume is capped by compiled `safe-outputs` (`add-labels` → `max:`, default 5 per item)
- Measured on this repo with Haiku: ~$0.10 and ~35s of model time per run (total wall time ~4–5 min, mostly Actions overhead)

## Table of contents

- [How the learning works](#how-the-learning-works)
- [How a run executes](#how-a-run-executes)
- [Repository layout](#repository-layout)
- [Installation](#installation)
- [Migrating from Dosu's auto-labelling](#migrating-from-dosus-auto-labelling)
- [Size and LGTM labels (optional companion)](#size-and-lgtm-labels-optional-companion)
- [Customization](#customization)
- [Security notes](#security-notes)
- [Tips](#tips)
- [Uninstall](#uninstall)
- [Additional Resources](#additional-resources)
- [License](#license)

## How the learning works

One workflow, two modes, selected by the triggering event:

1. **Labeling mode** (issue/PR `opened`): the agent reads the item (title, body, and for PRs the changed files + a diff summary), builds a table of your repo's labels, pulls the most similar past corrections from the memory branch as few-shot examples, predicts labels (reasoning group-by-group when the label set is large and prefix-structured), self-checks to prune redundant or orphaned labels, and applies the result via the `add-labels` safe output. It records what it applied in `predictions.jsonl`. Once the store outgrows ~30 entries, a deterministic BM25 prefilter (a `pre-agent-steps:` script, zero model cost) ranks the entire store against the new item and hands the agent the top 25 candidates — relevance beats recency, prompt tokens stay flat as the store grows, and the ranked candidates land in the run artifacts so retrieval is inspectable.
2. **Feedback mode** (issue/PR `labeled`/`unlabeled` by a human): if the item is one the workflow previously labeled, the agent snapshots the item's *current* labels — removed labels are gone, added labels are present, kept labels are reinforced — and upserts that as the ground-truth entry for the item in `feedback-issue.jsonl` or `feedback-pull_request.jsonl`.

All three files live on a `memory/auto-label` branch in your repository (managed by gh-aw's [repo-memory](https://github.github.com/gh-aw/reference/repo-memory/)), so the learning is per-repo by construction, inspectable with `git log`, and resettable by deleting the branch.

Two details from GitHub Actions:

- Labels applied by the workflow itself (via the default `GITHUB_TOKEN`) don't trigger new workflow runs, so the bot never learns from its own actions.
- Concurrency is grouped per issue/PR number, so rapid label changes on one item collapse into the latest run, and the per-item upsert keeps the store consistent. Adding five labels at once fires five runs, but the group cancels all except the last — which snapshots all five labels in a single feedback entry anyway.

## How a run executes

The compiled `auto-label.lock.yml` is a six-job pipeline built around one invariant: **the AI never holds a write token**.

| Job | Role |
| --- | --- |
| `activation` | Gate + prompt factory: role/fork checks, token-spend guardrail, renders the prompt |
| `agent` | The AI, read-only: runs the BM25 prefilter, then the LLM with read-only GitHub tools inside a network firewall. "Applying a label" just writes a request to an outputs file |
| `detection` | An independent second model pass (same engine/model, no tools, never sees the original prompt) that scans the agent's output for prompt injection, exfiltration, or malicious content |
| `safe_outputs` | The only job with `issues: write`: validates the agent's requests against the compiled caps/allowlists and executes the label API calls — only if `detection` passed |
| `push_repo_memory` | Validates size/extension limits and commits the memory files to `memory/auto-label`, replaying onto the latest remote state if runs raced |
| `conclusion` | Assembles the run summary (the "agentic conversation" view) |

Notes for PR authors and maintainers:

- On pull requests the jobs appear in the **PR checks** UI like CI. Don't add them to required checks, it's a labeler, an API hiccup shouldn't block merges.
- The workflow deliberately does **not** trigger on `synchronize`, so pushing new commits to a PR doesn't burn another run. It labels once at open, then only reacts to label changes.
- No-op runs (nothing to label, or a label change that isn't a learnable correction) are logged in the run summary but not reported as issues (`noop: report-as-issue: false`).

## Repository layout

This repository keeps two copies of the Agentic Workflow markdown:

| Location | Role |
| --- | --- |
| `workflows/` | **Distribution** — the template for others to copy, please install from this. |
| `.github/workflows/` | **Runs in this repo** — where it should be for GitHub Actions, contains `auto-label.lock.yml` compiled from `gh aw compile`, and used for testing. |

The two `auto-label.md` files should stay in sync; when `.github/workflows/` is modified, the distribution copy should be updated.

## Installation

**Prerequisites**

- [GitHub Actions](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository) enabled
- [GitHub CLI](https://cli.github.com/) 2.0+
- AI account: [Copilot](https://github.com/features/copilot), [Claude](https://www.anthropic.com/), or [Codex](https://openai.com/api/)

**Repository secret** ([engine auth](https://github.github.com/gh-aw/reference/auth/)) — repo **Settings → Secrets and variables → Actions** (the wizard in Option A can help set this; Option B assumes you add it yourself)

| Engine  | Secret               |
| ------- | -------------------- |
| Copilot | `COPILOT_GITHUB_TOKEN` |
| Claude  | `ANTHROPIC_API_KEY`  |
| Codex   | `OPENAI_API_KEY`     |

The workflow defaults to Claude Haiku in YAML frontmatter (`engine: id: claude, model: haiku`) — the same model family Dosu's hosted auto-labelling uses. Use `ANTHROPIC_API_KEY` unless you change the engine and recompile.

### Option A: add-wizard (recommended)

Run from a clone of the repository where you want the bot (you need write access so the wizard can open a PR if needed).

```bash
# 1. Authenticate with GitHub
gh auth login

# 2. Install the gh-aw CLI extension
gh extension install github/gh-aw

# 3. Add the workflow (sets secret, adds workflow, opens a PR — may need to manually merge)
# add a `--skip-secret` flag if you wish to set secret via GitHub UI instead
gh aw add-wizard dosu-ai/auto-label/auto-label

# 4. Pull locally (if needed)
git pull
```

### Option B: Manual setup (alternative)

In a local clone of the target repository, download the distribution markdown ([`workflows/auto-label.md`](https://github.com/dosu-ai/auto-label/blob/main/workflows/auto-label.md) on the default branch; see [Repository layout](#repository-layout)), compile, commit, and push.

```bash
# 1. Install gh-aw
gh auth login
gh extension install github/gh-aw

# 2. Add your engine secret in repo Settings → Secrets and variables → Actions
# ANTHROPIC_API_KEY (Claude), COPILOT_GITHUB_TOKEN (Copilot), or OPENAI_API_KEY (Codex)

# 3. Download, compile, and push
mkdir -p .github/workflows
curl -fsSL -o .github/workflows/auto-label.md \
  https://raw.githubusercontent.com/dosu-ai/auto-label/main/workflows/auto-label.md
gh aw compile auto-label
git add .github/ .gitattributes
git commit -m "Add auto-label workflow"
git push
```

**Run**

The workflow is event-driven: open an issue or PR and it labels it. There is no schedule. You can smoke-test with a throwaway issue after installing, then correct its labels by hand and watch the correction land on the `memory/auto-label` branch.

## Migrating from Dosu's auto-labelling

**Prefer to hand this to a coding agent?** Paste the prompt below — it follows [`dosu_migration.md`](dosu_migration.md) to install the workflow and map your Dosu settings. **Replace the values with your own Dosu settings** before sending (those shown are examples):

```
Migrate this repository from Dosu's hosted auto-labelling to auto-label by following
https://raw.githubusercontent.com/dosu-ai/auto-label/main/dosu_migration.md

Carry over my existing Dosu auto-label settings so behavior stays the same. My settings:
- selected labels: all repository labels except `wontfix` and `duplicate`
- guidelines: "Prefer area/* labels; only use `question` when no other label fits."
- size labels: enabled
- LGTM label: enabled

Use the Claude engine. Install non-interactively, map my settings, then stop before
committing so I can review — and remind me to add the ANTHROPIC_API_KEY secret and turn
off Dosu's auto-labelling for this repo.
```

To migrate by hand, follow [`dosu_migration.md`](dosu_migration.md) directly.

**Turning off Dosu's auto-labelling** (so the two systems don't label the same items): auto-labeling is configured per Agent in the Dosu app. In [app.dosu.dev](https://app.dosu.dev), open **Agents**, select the GitHub Agent for the repository, then disable **Auto-Label Issues** (in the Issues settings) and **Auto-Label Pull Requests** (in the Pull Requests settings) — or deselect every allowed label, which has the same effect. Disabling auto-labeling also stops Dosu's correction capture for the repo. The PR **Add Size Labels** and **Add LGTM Label** toggles are separate Dosu features with their own switches — if you use them, install the [companion workflow](#size-and-lgtm-labels-optional-companion) as a replacement before turning them off. See [Dosu's auto-labeling docs](https://app.dosu.dev/documents/19023667-75d8-48b4-ae7c-dff60fdb7219).

| Concept | auto-label |
| --- | --- |
| Model | Claude Haiku (default; engine configurable) |
| Label set | All repo labels minus `excluded-labels` (markdown body); optionally pin `allowed:` (frontmatter) |
| Labeling guidelines | `<repository_guidelines>` block in the markdown body |
| Correction storage | JSONL on the `memory/auto-label` branch, upserted by item URL |
| Example retrieval | Small stores (≤30): agent reads the raw store. Larger stores: a deterministic BM25 prefilter ranks the whole store → top 25 candidates → agent selects up to 15 most similar in-context, skipping near-duplicates and unrelated entries |
| "Bot was active here" check | `predictions.jsonl` lookup on the memory branch |
| Learning scope | Per repository (structural — the branch lives in the repo) |

Feedback history is not exported from Dosu; the workflow starts learning fresh from its first correction.

## Size and LGTM labels (optional companion)

Dosu's other two PR labeling features — **size labels** (`size:XS`–`size:XXL` by diff size) and the **LGTM label** (applied when a reviewer with write access approves) — are pure functions of PR metadata, so they don't need an AI model. This repo ships them as a plain GitHub Actions companion workflow, [`workflows/pr-size-lgtm.yml`](workflows/pr-size-lgtm.yml): no engine, no secrets, runs in seconds, free.

Install by copying the file (no compile step — it is not an agentic workflow):

```bash
curl -fsSL -o .github/workflows/pr-size-lgtm.yml \
  https://raw.githubusercontent.com/dosu-ai/auto-label/main/workflows/pr-size-lgtm.yml
git add .github/workflows/pr-size-lgtm.yml
git commit -m "Add PR size + LGTM labels companion workflow"
git push
```

Toggles live in the `env:` block at the top of the file — set `SIZE_LABELS` / `LGTM_LABEL` to `"true"` or `"false"` per feature, and tune the size thresholds, the excluded-file globs (lockfiles and generated code don't count toward size), and the label names there too.

Behavior notes:

- Size labels are recomputed on every push (`synchronize`) and swap rather than stack — `size:M` is removed when the PR grows to `size:L`. It labels fork PRs too: the workflow uses `pull_request_target`, which is safe here because it never checks out or executes PR code (keep it that way if you edit it).
- LGTM reconciles from the full review state (latest state-changing review per reviewer), so it is added on a qualifying approval and removed again if that approval is dismissed. Labels are created automatically if they don't exist.
- The main workflow's `excluded-labels` defaults include `size:` and `lgtm`, so the learner never applies these labels itself and never treats them as corrections — mechanical labels stay out of the training data. Keep those entries if you run this companion (or any other size/LGTM bot).

## Customization

- **Rename workflow:** rename the markdown file in `.github/workflows/`, then `gh aw compile <name>`, drop the old `.lock.yml` if it remains
- **Frontmatter**: AI engine and model, `safe-outputs` → `add-labels` → `max:`, fork-PR opt-in (`forks:`), repo-memory size limits. **Recompile** with `gh aw compile` after changes
  - **AI Engines:** e.g. `engine: copilot`; `engine: { id: claude, model: haiku }`; `engine: claude` (Sonnet); `engine: codex` (+ optional `model:`) — match the repo secret to the engine
- **Markdown body:** takes effect on the next run — no recompile needed unless frontmatter changed
  - `## Configuration`: `excluded-labels` (never applied, never learned), `max-examples`, `retrieval-window`, `max-example-length`, storage caps
  - `<repository_guidelines>`: free-text labeling guidance, the equivalent of Dosu's per-repo guidelines
- **BM25 prefilter tuning:** the constants live in the `pre-agent-steps:` script in frontmatter — `MIN_STORE` (31: below this the agent reads the raw store) and `TOP_K` (25 candidates). Edit and recompile. The script is stdlib-only Python; deleting the whole `pre-agent-steps:` block disables prefiltering entirely (the agent falls back to the newest `retrieval-window` entries)
- **Pin the label set:** to hard-restrict which labels can ever be applied (enforced at infrastructure level, not just in the prompt), set `safe-outputs: add-labels: allowed: [bug, "area/*", ...]` in frontmatter and recompile
- **Reset learning:** delete the `memory/auto-label` branch; the store starts fresh
- **Opt out of learning entirely:** remove `repo-memory:` from `tools:` and change both trigger `types:` to `[opened]` in frontmatter, then recompile. The workflow becomes a stateless labeler — no memory branch, no issue content stored in your repo, no runs on label changes. (The branch writes are performed by a dedicated job with `contents: write` on the ordinary per-job `GITHUB_TOKEN`; the AI agent's own token is read-only.)
- **Edit with a coding agent:** tell your agent to use https://raw.githubusercontent.com/github/gh-aw/main/create.md as the base spec so the agent follows gh-aw formatting and safety, and reference `auto-label.md` as the file to update

## Security notes

- The agent runs read-only; label writes go through gh-aw's sanitized [safe outputs](https://github.github.com/gh-aw/reference/safe-outputs/), and the workflow is instructed to treat issue/PR content strictly as data. Worst-case prompt injection from an issue body is a wrong label (capped at `max:` per item), not code execution or comment spam.
- Every write is additionally gated by the `detection` job — an independent model pass that scans the agent's output for injection artifacts and exfiltration before `safe_outputs` or the memory push run (see [How a run executes](#how-a-run-executes)). Roughly a quarter of each run's model spend pays for this auditor.
- Without `allowed:`, the `add-labels` safe output will create a label that doesn't exist if the agent hallucinates one — the prompt forbids selecting outside the repo's label table, but pinning `allowed:` makes it impossible.
- PRs opened **from forks are skipped by default** (a gh-aw guard). To label fork PRs, uncomment `forks: ["*"]` under `pull_request:` in the frontmatter and recompile — see [fork support](https://github.github.com/gh-aw/reference/fork-support/) for the tradeoffs.
- `roles: all` is required so issues opened by any user get labeled. Label-change (feedback) events still effectively require triage access, since GitHub only lets those users change labels.
- **Branch protection**: rules scoped to `main`/your default branch don't affect this workflow. But a rule whose pattern captures `memory/auto-label` (e.g. a ruleset targeting all branches) breaks the memory push — require-PR, signed-commits, and push-restriction requirements all reject the Actions bot's direct push, and every run turns red at the `push_repo_memory` job (labeling itself keeps working). Fix by adding `memory/**` to the ruleset's exclude patterns or granting the repository's GitHub Actions integration bypass. Force-push blocking is fine at any scope — the workflow never force-pushes; it replays onto the latest remote state.

## Tips

- **Billing** — LLM usage is charged by your chosen engine (via `COPILOT_GITHUB_TOKEN`, `ANTHROPIC_API_KEY`, or `OPENAI_API_KEY` in repo secrets). Every new issue/PR and every human label change triggers a run; in testing on this repo each run cost ~$0.10 with Haiku (including the threat-detection pass) regardless of store size, since the BM25 prefilter keeps prompt tokens flat. To inspect a run: **Actions** → the workflow run → the agent summary log. From your repo clone you can also use `gh aw logs` and `gh aw audit`.
- **Inspect what it has learned** — the correction records are ordinary files on the `memory/auto-label` branch (switch to it in the branch dropdown, or `git fetch origin memory/auto-label && git show FETCH_HEAD:feedback-issue.jsonl`). Every entry is a commit named after the workflow run that wrote it, so `git log` is a full audit trail. You can also edit the store by hand — delete a bad correction, or bulk-seed known-good examples.
- **Inspect why examples were chosen** — when the BM25 prefilter ran, its ranked candidates (`example-candidates.jsonl`, with scores) are uploaded in the run's `agent` artifact, and the agent cites the scores in its reasoning in the run summary.
- **It won't fight you** — the workflow never removes labels and never re-labels an item after opening, so human labeling always wins; corrections are absorbed silently into the store.

## Uninstall

Delete `.github/workflows/auto-label.md` and `.github/workflows/auto-label.lock.yml` (and `.github/workflows/pr-size-lgtm.yml` if you installed the companion), commit, and optionally delete the `memory/auto-label` branch to remove the learned corrections.

## Additional Resources

- [GitHub Agentic Workflows — Quick Start](https://github.github.com/gh-aw/setup/quick-start/)
- [Repo Memory Reference](https://github.github.com/gh-aw/reference/repo-memory/)
- [Safe Outputs Reference](https://github.github.com/gh-aw/reference/safe-outputs/)
- [Engine & Auth Setup](https://github.github.com/gh-aw/reference/engines/)
- [better-stale-bot](https://github.com/dosu-ai/better-stale-bot) — sibling project, an AI stale-issue bot built the same way

## License

Apache License 2.0 — see [LICENSE](LICENSE).

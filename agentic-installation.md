# auto-label agentic installation guide

A prompt for a coding agent (Claude Code, Copilot, Codex, or similar with shell + `gh`
CLI access) to install [auto-label](https://github.com/dosu-ai/auto-label), the
open-source AI auto-labeler built on
[GitHub Agentic Workflows](https://github.github.com/gh-aw/), into a repository. It
also covers migrating from Dosu's hosted auto-labelling, since the two behave the same.

A human can also follow these steps directly.

**Not coming from Dosu?** Every step still applies; treat the two Dosu-specific ones
generically. Step 3 becomes "set your label policy and guidelines from scratch" (all
fields have working defaults), and Step 9 becomes "turn off any other labeling bot so
two systems don't label the same items."

---

## Context

**auto-label** reads each new issue or PR and predicts labels from the repository's
existing label set, learning from human corrections over time. It runs as an
event-driven GitHub Actions workflow in the target repository. The user owns and hosts
it, and the learned corrections live on a `memory/auto-label` branch in their own repo.

This matches the behavior of Dosu's hosted auto-labelling, so it is a drop-in
replacement. Your job is to install it; when the user is migrating from Dosu, also
carry their existing Dosu settings across so behavior does not silently change.

## Inputs

Collect (or ask the user for) the following. Every field is optional; fall back to the
defaults when a value is unknown.

- `repo` — target repository in `owner/repo` form
- `dosu_config` — the user's current Dosu auto-label settings:
  - `selected_labels` — which labels Dosu was allowed to apply (Dosu default: labels
    selected in Agent settings; often "all labels except a few")
  - `guidelines` — free-text labeling guidance configured in Agent settings
    (Dosu default: none)
  - `surfaces` — whether auto-labelling was enabled for issues, PRs, or both
    (Dosu default: both)
  - `size_labels` — whether Dosu's Add Size Labels was enabled (Dosu default: off)
  - `lgtm_label` — whether Dosu's Add LGTM Label was enabled (Dosu default: off)
- `ai_engine` — `claude`, `copilot`, or `codex` (default: `claude`, model Haiku —
  the same model family Dosu uses)

## Configuration mapping (read this before editing anything)

Dosu selects labels by allowlist in Agent settings; auto-label uses the same model,
expressed as two case-insensitive glob lists in frontmatter (`safe-outputs` →
`add-labels`): `allowed:` (default `["*"]`, meaning every repository label) and `blocked:`
(the except-list, which always wins). Map explicitly:

| Setting | Dosu | auto-label | Where it lives |
| --- | --- | --- | --- |
| Label set | Allowlist in Agent settings | `allowed:` (default `["*"]`) + `blocked:` (default: `*stale*`, `*help wanted*`, `*agentic-workflows*`, `size:*`, `*lgtm*`, `*auto-merge*`) | YAML frontmatter → `safe-outputs` → `add-labels` |
| Guidelines | Agent settings free text | `<repository_guidelines>` block | Markdown body |
| Surfaces (issues/PRs) | Toggles in Agent settings | `on:` triggers | YAML frontmatter |
| Max labels per item | — | `safe-outputs` → `add-labels` → `max:` (default 5) | YAML frontmatter |
| Learned corrections | Dosu's database | `memory/auto-label` branch (starts empty) | Managed automatically |
| Size labels | Add Size Labels toggle | Companion workflow, `SIZE_LABELS` env toggle | `pr-labels.yml` (plain Actions, Step 5) |
| LGTM label | Add LGTM Label toggle | Companion workflow, `LGTM_LABEL` env toggle | `pr-labels.yml` (plain Actions, Step 5) |
| Auto-merge label | — (no Dosu toggle) | Companion workflow, `AUTO_MERGE_LABEL` env toggle | `pr-labels.yml` (plain Actions, Step 5) |

Mapping `selected_labels` (both modes require recompile):

- If the user selected **most labels with a few exceptions**: keep `allowed: ["*"]`
  and add the exceptions to `blocked:`. Keep the existing blocked defaults.
- If the user selected a **small explicit set**: replace `["*"]` with exactly that
  set in `allowed:` (globs supported, e.g. `"area/*"`). This is enforced at
  infrastructure level and guarantees no new label is ever invented, the same
  guarantee Dosu's hosted auto-labelling makes.

Two things to keep straight, because they decide whether you must recompile:

- **Markdown body** (`## Configuration` tuning values, `<repository_guidelines>`) is
  imported at runtime. Edits take effect on the next run with **no recompile**.
- **YAML frontmatter** (label policy `allowed:`/`blocked:`, `safe-outputs`, `engine`,
  triggers, fork opt-in) is compiled into the `.lock.yml`. Any edit here **requires
  `gh aw compile`**.

**Feedback history does not migrate.** Dosu's stored corrections cannot be exported
into the memory branch; the workflow starts learning fresh from its first human
correction. Tell the user this explicitly.

---

## Installation steps

### Step 1 — Validate prerequisites

```bash
gh auth status                       # must be authenticated with write access to `repo`
gh extension install github/gh-aw    # no-op if already installed
gh extension upgrade github/gh-aw    # ensure it's current
gh repo view {repo}                  # confirms the repo exists and is reachable
```

Also confirm GitHub Actions is enabled for the repo (Settings → Actions → General). If
it's disabled the workflow will never run.

### Step 2 — Install auto-label

From a local clone of the target repo, use the **non-interactive** command, best for an
autonomous agent: it downloads the distribution markdown and compiles the lock file
without prompting.

```bash
gh aw add dosu-ai/auto-label/auto-label
```

This creates:
- `.github/workflows/auto-label.md` — editable source (frontmatter + instructions)
- `.github/workflows/auto-label.lock.yml` — the compiled workflow that actually runs
- `.gitattributes` — marks the `.lock.yml` as generated

> **Human alternative:** `gh aw add-wizard dosu-ai/auto-label/auto-label` is
> interactive: it prompts for the engine secret and can open a PR. Do **not** use the
> wizard from an unattended agent; it will hang waiting for input. Use `gh aw add` above.

### Step 3 — Map Dosu configuration

Open `.github/workflows/auto-label.md`.

**A. Label set — YAML frontmatter, `safe-outputs` → `add-labels`:**

Follow the mapping rules above. Do not remove the defaults from `blocked:`:
`*stale*` prevents fighting stale bots, `*agentic-workflows*` keeps the workflow off
issues opened by other agentic workflows, and `size:*` / `*lgtm*` / `*auto-merge*`
keep mechanical PR labels (from the Step 5 companion or any similar bot) out of the
learning data.

**B. Guidelines — markdown body, `<repository_guidelines>` block:**

Paste the user's Dosu guidelines verbatim between the tags. Leave the block empty if
they had none.

**C. Surfaces — YAML frontmatter, `on:` (only if the user disabled one):**

If Dosu only labeled issues, delete the `pull_request:` trigger block; if only PRs,
delete the `issues:` block. Requires recompile.

**D. Engine — YAML frontmatter, `engine:` (only if `ai_engine` is not `claude`):**

```yaml
# Claude (default) — Haiku:
engine:
  id: claude
  model: haiku

# Copilot:
engine: copilot

# Codex:
engine: codex
```

**E. Fork PRs (ask the user):** PRs opened from forks are skipped by default. If the
repo is a public project where most PRs come from forks and the user wants them
labeled, uncomment `forks: ["*"]` under `pull_request:` and recompile. Point out the
tradeoff: any fork PR can then trigger an agent run (the agent is read-only and label
writes stay capped and sanitized).

### Step 4 — Recompile (whenever you touched frontmatter)

If you changed **anything in the YAML frontmatter** in Step 3 (and mapping the label
set always does, via `allowed:`/`blocked:`), recompile:

```bash
gh aw compile auto-label
```

Skip only if you changed nothing but the markdown body (guidelines, tuning values);
the existing `.lock.yml` imports the body at runtime.

### Step 5 — Optional: install the size/LGTM companion workflow

Only if the user had **Add Size Labels** or **Add LGTM Label** enabled in Dosu
(`size_labels` / `lgtm_label` inputs). These are deterministic features replaced by a
plain (non-agentic) Actions workflow that needs no engine, secrets, or compile step:

```bash
curl -fsSL -o .github/workflows/pr-labels.yml \
  https://raw.githubusercontent.com/dosu-ai/auto-label/main/workflows/pr-labels.yml
```

Then set `SIZE_LABELS`, `LGTM_LABEL`, and `AUTO_MERGE_LABEL` in the file's `env:`
block to `"true"` or `"false"` to match the user's settings. Do not add a checkout step to this workflow:
it uses `pull_request_target` and is safe only while it never executes PR code.

### Step 6 — Configure the engine secret

The secret cannot be set by the agent's own credentials; it must be the user's key.
Add it in the repo (Settings → Secrets and variables → Actions → New repository secret):

| Engine | Required secret |
| --- | --- |
| `claude` | `ANTHROPIC_API_KEY` |
| `copilot` | `COPILOT_GITHUB_TOKEN` |
| `codex` | `OPENAI_API_KEY` |

You may run `gh secret set {SECRET_NAME} --repo {repo}` to set it interactively, but **do
not paste, echo, or hardcode the key value**; let the user supply it at the prompt or via
the GitHub UI.

### Step 7 — Commit and push

```bash
git add .github/ .gitattributes
git commit -m "chore: install auto-label workflow"
git push
```

Prefer a branch + PR if the repo protects `main`. Do not commit unrelated untracked files.

### Step 8 — Verify

The workflow is event-driven (no schedule). Verify with a throwaway issue:

```bash
gh issue create --repo {repo} --title "Test: auto-label smoke test" \
  --body "Opening to verify the auto-label workflow runs. Safe to close."
gh run list --workflow=auto-label.lock.yml --limit=1   # check status
```

Confirm the run succeeds in the **Actions** tab and labels appear on the test issue
(or the run no-ops with a reason if nothing fits). Then change a label on the test
issue by hand and confirm a second run records the correction: the
`memory/auto-label` branch should appear with a `feedback-issue.jsonl` commit. Close
and clean up the test issue afterward.

If a run fails, inspect it with `gh aw logs` / `gh aw audit` and recheck the secret.

### Step 9 — Turn off Dosu's auto-labelling

Tell the user to disable Dosu's auto-labelling for this repository so the two systems
don't label the same items. Leaving both on double-labels new items and pollutes both
systems' feedback. Auto-labeling is configured per Agent
([Dosu's docs](https://app.dosu.dev/documents/19023667-75d8-48b4-ae7c-dff60fdb7219)):

1. In [app.dosu.dev](https://app.dosu.dev), open **Agents** and select the GitHub
   Agent for the repository.
2. In the **Issues** settings, disable **Auto-Label Issues**.
3. In the **Pull Requests** settings, disable **Auto-Label Pull Requests**.
   (Deselecting every allowed label has the same effect as disabling.)

Disabling auto-labeling also stops Dosu's correction capture for the repo. Dosu's
**Add Size Labels** and **Add LGTM Label** are separate toggles: if you installed the
companion workflow in Step 5, turn the corresponding Dosu toggles off too (the
companion replaces them); otherwise leave them per the user's preference.

---

## Error handling

- `gh aw` command fails → `gh extension upgrade github/gh-aw`, then retry.
- Compile fails → validate YAML frontmatter syntax; common mistakes are using
  `allowed-labels:` instead of `allowed:`, bad indentation under `safe-outputs`, or
  putting `roles:` at the top level instead of under `on:`.
- Run fails immediately → the engine secret is usually missing or misnamed; confirm it
  matches the table in Step 6 for the selected engine.
- Workflow never triggers on new issues → the `.lock.yml` wasn't committed, or Actions
  is disabled; re-check Steps 4 and 7.
- No feedback recorded after a label change → expected if the workflow didn't label
  that item (it only learns from corrections to its own predictions), or if the actor
  was a bot.

## Notes

- The memory branch (`memory/auto-label`) is created automatically on first write;
  deleting it resets learning.
- The workflow never removes labels and never re-labels after opening; human labeling
  always wins.
- Every new issue/PR and every human label change triggers a small model run; billing
  goes to the engine secret's account. The companion workflow costs nothing.

## Output — summarize when done

1. Repository installed into
2. Config applied: excluded labels / allowlist, guidelines, surfaces, engine, and
   whether the size/LGTM companion was installed and how its toggles were set
   (when migrating from Dosu, call out any delta from the user's old Dosu values)
3. Whether the smoke-test run succeeded (labeling and feedback capture)
4. Remaining manual steps for the user (add API key secret, disable Dosu
   auto-labelling including Size/LGTM toggles if replaced, optionally enable fork PRs)

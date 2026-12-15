# Interview script

Ask one question at a time and wait. Silence is not consent. The defaults below
are suggestions, not answers.

## 0. Preflight

Say: "I will check the repository first. Nothing is written in this step."

Run `scripts/doctor.sh` from the repository root. Report the repo, remote host,
branch, clean/dirty state, existing Talooner files, existing CI, legacy Talooner
files, ignored target paths, Docker and pinned image status, and which credential
names are present. Never print a value.

Stop conditions:

- Not a git repository, or the current directory is not the repository root.
- The working tree is dirty. Ask the user to commit or stash.
- Docker is missing or the pinned image cannot run.
- The remote is ambiguous. Ask instead of guessing.

If `legacy_talooner_files` is not `none`, read them before writing anything and
plan a migration. Do not create a parallel `.talooner/` ruleset.

If `ignored_targets` is not `none`, plan precise `.gitignore` negations for those
paths. A generated file that git ignores never reaches CI.

Read `AGENTS.md` or `CLAUDE.md` if present, but do not modify them.

## 1. Scope and consent

Question: "May I read the repository to propose sensitive paths and reviewers?"

Levels:

- **Layout only** — folder names, manifests, CI, CODEOWNERS, README.
- **Targeted (default)** — layout plus the folders the user approves, dependency
  manifests, CI, and existing docs.
- **Deep** — source and tests in the approved folders.

Say plainly: "Your coding agent reads the files locally, with your consent. That
analysis goes to your agent and its model, not to Talooner. Talooner never
receives code. In CI, Talooner sends forge API calls, your own model provider
calls where a rule asks for them, the license check, and a run summary."

Do not read source before an explicit yes.

If the user says no: stay at layout only, write the spec from what they tell you,
leave guides out, and still write `.talooner/architecture.yaml` entries for the
top-level code roots the layout shows. Without that file there is no AI review.

## 2. License

Question: "Do you already have a Talooner license key with AI review?"

No:

- Free demo: `https://talooner.dev/#pilot`.
- Open source: `https://talooner.dev/#apply-open-source`.
- Explain the 10-day demo.
- Ask the user to export `TALOONER_LICENSE_KEY` in their shell, then wait.
- Do not accept the key in chat.

Yes:

- Ask them to export it in the shell.
- Run `scripts/decode-license.sh`.
- Read only `ai_review`, `expired` and `expires`.
- If `expired=yes`: say it may be an old key, send them to their license page for
  the current key, then run the decode again.
- If `ai_review=no`: say this key does not include AI review. If they upgraded or
  applied for a demo or open-source license, get the current key first.
- If `format=bad` or `format=unknown`: stop and explain how to copy the full key.
- Never treat a local `valid` as proof the license is active. The online check on
  the first CI run is authoritative.

Stop until the user confirms the current key includes AI review.

The agent's shell may not see a variable exported in an interactive shell. Ask the
user to put credentials in `~/.zshenv` or start the agent from that shell. Check
presence only; never print a value.

## 3. AI review provider

Question: "Which model provider should AI review use?"

- Anthropic: `ANTHROPIC_API_KEY`, default model `claude-sonnet-5-5`.
- OpenAI: `OPENAI_API_KEY` plus `TALOONER_MODEL`.
- OpenAI-compatible: `TALOONER_MODEL_BASE_URL`, `TALOONER_MODEL`,
  `TALOONER_MODEL_API_KEY`.
- OpenCode Go (already-paid subscription): `TALOONER_MODEL_BASE_URL=https://opencode.ai/inference/go/openai/v1`,
  `TALOONER_MODEL` (a paid Go model id, e.g. `deepseek-v4.1-flash`),
  `TALOONER_MODEL_API_KEY` (your OpenCode key; a service-account key works in
  CI), and `TALOONER_MODEL_HEADERS=x-opencode-session=<per-run id>`. Use the
  `/inference/go` path: `/inference/openai` bills workspace balance instead of
  the subscription. The header is required on every request; missing or empty
  returns HTTP 400. Free-tier model ids return HTTP 403 to non-OpenCode
  clients. Current paid models are listed at
  `https://opencode.ai/inference/go/v1/models`.

Ask for the provider's exact model id. Do not infer it from another provider's
catalog, and do not assume the config sanity check calls the model; it does not.
Ask the user to export the key (and `TALOONER_MODEL_HEADERS` for OpenCode Go) in
the shell. Do not take the value in chat. Explain that the provider bills the
calls, not Talooner; with OpenCode Go the calls are covered by the subscription
the user already pays for. Stop if no key is present.

## 4. Context decision model

Question: "Which context decision model will you use?"

- **SubQ Snap (recommended)** — [SubQ](https://subq.ai/),
  `CDM_URL=https://api.subq.ai/v1/systemone`, backend `subq`, default model
  `subq-snap-preview`.
- **Jev** — [Jev](https://typesafe.ai/),
  `CDM_URL=https://api.typesafe.ai/v1/systemone`.

Ask the user to export `CDM_URL` and `CDM_TOKEN`, and optionally `CDM_MODEL`.
Explain SubQ data retention: turn on zero data retention before it sees real
code. Jev is supported too. Stop if either value is missing. Both AI review and a
decision model are required.

## 5. Forge and token

Say what was detected.

- **GitHub Actions** supplies `GITHUB_TOKEN`; no new secret. The repository
  setting "Allow GitHub Actions to create and approve pull requests" must be on.
  A team review request with `GITHUB_TOKEN` fails with a 422; use `do assign` or a
  user target unless the user supplies a PAT/GitHub App.
- **GitLab** needs a project or group access token with the Developer role and
  the `api` scope, stored as a masked `GITLAB_TOKEN` CI/CD variable. Do not ask
  for the value.
- **Self-managed GitLab** sets `CI_API_V4_URL` inside CI. Outside CI the user
  sets `GITLAB_API_URL`. Confirm the host.

## 6. Advice mode

Question: "Should blocking verdicts be advisory for the first weeks?"

Explain `TALOONER_ADVICE_MODE=1`: blocking verdicts exit 0, the check reports
"Changes requested (advisory)", and Talooner writes no `REQUEST_CHANGES` or
unapprove. Runtime errors still exit 1. Recommend enabling it for the first weeks.
Default yes.

## 7. Sensitive paths

Propose paths from folder layout and CODEOWNERS: `.talooner/` (always), auth and
permissions, payments and billing, migrations, deploy and infrastructure, CI,
secrets, public APIs, data deletion.

`.talooner/` is the policy itself. A PR author must not be able to edit the rules
that judge the PR without another person reviewing it.

For each, ask:

- What is this code responsible for?
- Who reviews it? A GitHub team slug, a GitLab group, or a list of users.
- Should a change hold the merge while blocking is on?
- How is it released? Default: a human approval on the head commit
  (`review.human.approved`, or `review.<team>.approved` on GitLab), with
  `review.changes_requested` false. A gate with no release condition is a PR
  nobody can merge.
- Who is the fallback reviewer when the owner is away?

Confirm, drop or add. Never invent a business rule.

If there is no CODEOWNERS and no team mapping, do not use
`do assign "pr" attr "user.owner"`; it resolves to nobody on a new file. Use a
confirmed user target, or leave the assignment out and keep the block and comment.
A team `do require` is for GitLab or a PAT/GitHub App, not GitHub Actions'
`GITHUB_TOKEN`.

## 8. Extra rules

Ask only where they apply:

- Must PRs have a description?
- Large and huge PR thresholds? Defaults 500 and 1500 lines.
- Must new dependencies get a security review? Only if a manifest exists.
- Must migrations get a DBA review? Only if migrations exist.
- Are generated, vendor or lockfile-only PRs special-cased?
- Anything else?

## 9. Auto-approve

Default no. Explain that auto-approve is the riskiest rule. If requested, require
confirmed test and lint check names, and approve only small, tested, documented,
non-sensitive, non-draft PRs with no open gate. Add tests for unset facts and
critical paths.

Say plainly:

- It is PR-level and cannot see `unit.*` facts. A unit-level AI block still wins
  because `block` beats `approve`; the approval comment can look contradictory.
- On GitLab the bot's approval counts toward required approvals. That is a policy
  decision, not a convenience.
- If check names are not confirmed, `pr.tests_passing` is unset and auto-approve
  never fires. Leave it that way rather than guessing.

## 10. Check names

Detect test and lint jobs from CI.

- GitHub: the job `name` or id is the check-run name.
- GitLab: the job key is the commit status name.

Ask the user to confirm. Write `.talooner/config.yaml` only with confirmed names.
If unsure, leave the section commented. Then `pr.tests_passing` and
`pr.lint_passing` stay unset, so auto-approve never fires.

Before committing, run `git check-ignore -v .talooner/config.yaml`. A bare
`config.yaml` credential rule matches it at any depth; add
`!.talooner/config.yaml` after that rule. The same trap applies to
`.talooner/rules.tln.test` when the repo ignores `*.test`.

## 11. AI review units

Question: "Which folders should AI review read?"

Say plainly: `.talooner/architecture.yaml` is what turns AI review on. With no
entry at all, Talooner sends no code units, so the model never reads the change
and no inline comment can ever be posted — only the one summary comment. A folder
with no entry is invisible to AI review, which is how a `pkg/` move quietly goes
unreviewed while a ruleset of nine rules says it is fine.

So this question has a floor: at least one entry per top-level code root, always,
even when the user wants no guides and no extra tokens. Beyond that floor, each
entry costs tokens on every review, so cover the code that matters rather than
the whole tree.

Propose candidate folders from the approved analysis, not just sensitive ones:
`src/`, `lib/`, `app/`, `internal/`, `pkg/`, `services/`, then narrow from there.
Name the folders left without an entry, and say a change there is reviewed by
rules only.

First build a stack profile per root from the manifests and approved analysis:
language, framework, version. Use it to propose roots and candidate guide
sections (`references/guide-prompts.md`). Ask which existing docs, ADRs or
linter rules to reuse.

For each selected folder ask the five questions:

1. What must never happen here?
2. What has actually broken, or caused an incident?
3. What do reviewers always comment on?
4. What is fine and should not be commented on?
5. Show me one file that is the example to follow.

Write `architecture.yaml` entries for every confirmed folder, with `doc_ref` only
where the user answered the questions above, and `docs/guides/<area>.md` in the
template shape for each of those. Turn 1–3 into `###` sections, 4 into
`review.md` or `## Advice`, 5 into a golden example under `## Specs`. If the user
has no opinion on a question, leave the section out. Check each section against
the current code and report violations; do not fix them silently.

## 12. Repo-wide guidelines

Ask for concrete rules that apply to every review. Write `.talooner/review.md`
only when there are real guidelines, and keep it under 16 KiB.

If a guideline contradicts the current code (for example "no comments in source"
in a repository full of comments), report the contradiction and ask whether to
keep it as advice, reword it, or drop it. Do not ship a blocking guideline the
codebase already violates.

## 13. PR and commit

Ask:

- Draft or ready PR/MR? Default draft.
- Branch name? Default `talooner/onboard`.
- Commit message.
- Leave it local only, or push after approval?

Stage explicit paths only. Never use `git add -A` or `git add .`. Record every
branch this run creates; if cleanup is requested, delete only those and list the
others for the user.

## 14. Anything else

Ask whether there is anything else Talooner should know.

## After the PR

After merge, follow `references/post-merge-check.md`. Confirm
`.talooner/config.yaml` reached the base branch, then open a throwaway PR touching
a sensitive path and check the comment, block and assignment. Close it without
merging.

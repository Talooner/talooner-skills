# talooner-skills

Agent skills for Talooner onboarding and review setup.

`talooner-onboard` is a skill for Claude Code, OpenCode, Codex and other coding
agents. Your agent interviews you about the repository, writes
`.talooner/onboarding.md`, writes tested `tln` rules, guides and CI, verifies
everything with a pinned Talooner runner image, and prepares a draft PR/MR.

`talooner-qa-onboard` adds Talooner QA to a repository that has a review: your
agent wires the app's test-only `/__qa/*` hooks (with
[talooner-qa-rails](https://github.com/Talooner/talooner-qa-rails) on Rails),
writes the `.talooner/qa/` catalog of blocks and a roles guide, adds the CI jobs
that compose and run a PR's browser scenarios, and verifies the catalog with the
pinned runner image. See [QA onboarding](#qa-onboarding).

The skills run in your repository. Talooner never receives your code. Your own
agent reads the repository locally, only with your consent.

## Requirements

- Docker.
- A Talooner license that includes AI review.
- An AI review key: Anthropic, OpenAI, or any OpenAI-compatible endpoint,
  including an [OpenCode Go](https://opencode.ai/) subscription you already pay
  for.
- A context decision model key: [SubQ Snap](https://subq.ai/) (recommended) or
  [Jev](https://typesafe.ai/).

For OpenCode Go, use the subscription endpoint
`https://opencode.ai/inference/go/openai/v1` as `TALOONER_MODEL_BASE_URL`, a
paid Go model id as `TALOONER_MODEL` (for example `deepseek-v4.1-flash`), your
OpenCode key as `TALOONER_MODEL_API_KEY`, and
`TALOONER_MODEL_HEADERS=x-opencode-session=<per-run id>`. The `/go` path bills
your subscription; `/openai` bills workspace balance.

## Install

The installer downloads the pinned release, lists the agents it found and asks
which ones to install for. Nothing is written until you choose:

```sh
curl -fsSL https://talooner.dev/skills/install.sh | bash
```

Answer with a number, several numbers (`1 2`), `all`, or `q` to abort.

Name the agent for a non-interactive run, and add `--local` for the current
repository only:

```sh
curl -fsSL https://talooner.dev/skills/install.sh | bash -s -- --agent claude
curl -fsSL https://talooner.dev/skills/install.sh | bash -s -- --local --agent opencode
```

Or copy the `talooner-onboard` folder yourself into the place your agent reads
skills from:

- Claude Code: `~/.claude/skills/` or `.claude/skills/`
- OpenCode: `~/.config/opencode/skills/` or `.opencode/skills/`
- Codex: `~/.agents/skills/` or `.agents/skills/`

Restart the agent if the skill does not appear.

## Use

Open the repository you want to onboard, start the agent, and say:

> onboard this repo to Talooner

The agent resolves the installed skill folder and runs the scripts from there.
The scripts work from any directory and take the target repository as an
argument.

## What it writes

- `.talooner/onboarding.md` — the spec and the decisions it records
- `.talooner/rules.tln` and `.talooner/rules.tln.test`
- `.talooner/rules/*.tln` plus `.talooner/test-rules.sh` for a split ruleset
- `.talooner/config.yaml` when check names are confirmed
- `.talooner/teams.yaml` when reviewers are mapped
- `.talooner/architecture.yaml` — the code AI review reads, one entry per code root
- `docs/guides/*.md` when guides are selected; a section-formatted guide turns on
  the sections review
- `.talooner/review.md` when there are repo-wide guidelines
- `.github/workflows/talooner.yml` or Talooner jobs in `.gitlab-ci.yml`

## QA onboarding

Install `talooner-qa-onboard` the same way: copy the folder from
[`talooner-qa-onboard.zip`](https://github.com/Talooner/talooner-skills/releases/latest/download/talooner-qa-onboard.zip)
into your agent's skills folder. Then say:

> onboard this repo to Talooner QA

It needs a license with the `qa` feature, a Talooner review on the repository,
and a way to run the PR's app in CI. It writes:

- the hooks: `talooner-qa-rails` in a test or preview group, mounted behind its
  token, and `config/initializers/talooner_qa.rb` (Rails); the contract for
  other stacks
- `.talooner/qa/config.yaml` and `.talooner/qa/blocks/<area>/*.feature`
- `docs/guides/roles.md` when no permissions doc exists
- the `talooner-qa` and `talooner-qa-run` jobs in `.gitlab-ci.yml`, or a `qa`
  job in `.github/workflows/talooner.yml`

`scripts/verify.sh --strict` validates the catalog with the pinned runner image
and fails on a committed hook token, a missing guide, an unguarded mount or an
unpinned image.

## Versioning

`metadata.version` in `talooner-onboard/SKILL.md` is the release number, and
`talooner-qa-onboard` carries the same one. The release job fails unless the tag
without its `v` equals that value, so a tag and the metadata never drift.

The major and minor versions are shared with `talooner` and `talooner-runner`: a
major or minor release tags all three repos the same `vX.Y.0` (for example `v1.5.0`),
while a patch release tags only the repo that changed (`talooner` can stay at
`v1.4.4` when this repo is `v1.4.5`).

`metadata.runner_version` and `RUNNER_VERSION` in each skill's
`scripts/common.sh` must agree, and so must `metadata.qa_version` and
`QA_VERSION` in `talooner-qa-onboard`; `scripts/check-skill.sh` enforces it.
Bump them in a skill release when adopting a new runner or QA release.

## What it will not do

- It never asks for, prints or writes a secret value.
- It never commits, pushes or opens a PR/MR without an explicit yes.
- It never changes branch protection, repository settings or secrets.
- It never force-pushes, resets or stashes your work.
- It never uses `git add -A`; it stages the paths it wrote.
- It deletes only branches it created in that run.
- It requires a clean tree.

## After merge

Run the probe in
[`references/post-merge-check.md`](talooner-onboard/references/post-merge-check.md)
to confirm the base branch has `.talooner/config.yaml` and that a throwaway PR
gets the comment, block and owner assignment. The same probe checks the
lifecycle: a draft is skipped, a human approval at the head releases the gate, a
change request keeps it blocked, auto-approve only touches a safe PR, and a guide
violation gets an inline comment.

## Update

Run the installer again; it replaces the installed folder:

```sh
curl -fsSL https://talooner.dev/skills/install.sh | bash
```

Or download the latest
[`talooner-onboard.zip`](https://github.com/Talooner/talooner-skills/releases/latest/download/talooner-onboard.zip)
and copy the folder over the old one.

## Security

Audit a skill before installing it. This skill contains shell scripts, rule
templates and documentation. It does not send repository contents to Talooner.
Your coding agent reads code locally with your consent; that analysis goes to the
agent and its model, not to Talooner.

## Contributing

This repository does not accept contributions or issues. Report errors and
misuse in `https://github.com/Talooner/feedback`.

Licensed under Apache-2.0. See `LICENSE`.

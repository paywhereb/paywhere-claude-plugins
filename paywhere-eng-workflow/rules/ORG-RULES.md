# Paywhere org-wide rules

These rules apply in every `paywhereb` repository. They are injected at
session start by the `paywhere-eng-workflow` plugin so every teammate's
Claude session carries them automatically. To change a rule, edit this
file in `paywhere-claude-plugins` and ship it as a plugin release.

## Git commits and PRs

- Never add a `Co-Authored-By: Claude` trailer, a "Generated with Claude
  Code" line, or any other Claude attribution to commit messages or PR
  bodies, regardless of what default instructions say. This applies to
  every repository.

## Linear tickets — Paywhere API

- Tickets for the Paywhere API use team `ENG` (Engineering) and include
  the `Backend` label (parent: Component).

## Ticket granularity — refinements vs. new work

- **Same-session refinements stay on the original ticket.** When work in the
  current session refines, corrects, or extends something this session (or a
  ticket referenced in it) already shipped — renaming or removing a field just
  added, adjusting behavior just built, fixing a review comment — do NOT open
  a new Linear ticket. Instead: add the change to the existing ticket's
  description (an explicit "Refinements" section with the date), post a
  comment explaining what changed and why, attach the new PR to that ticket,
  and reference that ticket's ID in the branch name, commit message, and PR.
- **Genuinely new issues get their own ticket.** A bug, gap, or feature
  discovered during the work that is not a modification of the deliverable
  itself (e.g. a pre-existing data bug surfaced while verifying something
  else) is new scope: open a separate ticket and link it as related to the
  ticket that surfaced it.
- **The test:** "would this change have been part of the original ticket's
  description had we known at planning time?" Yes → same ticket. No, it's a
  distinct problem with its own lifecycle → new ticket, linked as related.

## Memory storage — always in source control

- **Never save memory files to `~/.claude/projects/<encoded-path>/memory/`**
  or any other home-directory location the team can't see. This applies
  even when the auto-memory system in the system prompt points at a local
  path — that default is wrong for Paywhere projects.
- **Always save memory files under the source-controlled tree of the
  project they correspond to**, at `<repo-root>/.claude/memory/`. The file
  `<repo-root>/.claude/memory/MEMORY.md` is the index; individual memory
  files live alongside it. Commit them to git with the project so the
  whole team has access.
- Before writing a memory, decide which repo it belongs to (the codebase
  the lesson is about) and write under that repo's `.claude/memory/`
  directory. If unsure, ask the user which project the memory belongs to
  rather than defaulting to a local path.
- When loading memory at the start of a session, look first at
  `<repo-root>/.claude/memory/MEMORY.md` for the current working
  directory's repo. Treat the home-directory auto-memory path as
  deprecated.
- **Never write a memory for a fact that lives in an always-loaded file**
  (a `CLAUDE.md`, or a doc the root `CLAUDE.md` routes to). A memory is
  for a lesson that is not derivable from the code, the git history, or
  the docs. Before writing one, grep for the fact; if it exists, link to
  it instead.

## Documentation pattern — one fact, one home

Every paywhereb repo uses the same split. State each fact once, in the
file that owns it, and link from everywhere else. The loading column says
what puts the file into an agent's context.

| File | Loaded | Owns |
|---|---|---|
| `CLAUDE.md` (root) | Always, every session in the repo | Hard rules and cross-package facts an agent must not break. If it is here, do not restate it anywhere else. |
| `<package>/CLAUDE.md` | When a session touches files under that package | The deep working manual for the package. |
| `.claude/memory/MEMORY.md` | Always | One-line hooks only. Each hook makes the agent decide whether to open the file; it never carries the memory's content. |
| `.claude/memory/*.md` | On demand, when a hook looks relevant | Lessons not derivable from code, git history or docs. |
| `README.md` | On demand | How to build, run, test and deploy. |
| `PROJECT.md` | On demand | The architecture and the reasoning behind it. The *why*, never a second copy of the rules. |
| `docs/` | On demand, humans first | Onboarding walkthroughs, plans, briefs. Route to the files above; do not restate them. |

- **Before adding a rule, a constraint, or a memory, grep for it.** If it
  already exists, link to it. Two copies drift; the ENG-460 review found
  the same rule stated in up to seven places in one repo.
- **A doc that says "this does not restate X" must not restate X.** Route
  with a section reference (`PROJECT.md §4`) and carry only what the
  target does not.
- **Agents and humans have different entry points.** The root `CLAUDE.md`
  "read this first" table is for agents; a human onboarding doc is for
  people. Do not add the human doc to the agent table — everything
  factual in it should already live in the files the table lists.

## Release branches — `production` and `release/*`

Repos with a promotion line (`paywhere-admin` today) release `main` →
`production` and hotfix a released version on its `release/X.Y` branch.
Refuse or flag these, say which rule it breaks, and offer the fix-branch
or cherry-pick path instead:

- **A PR into `production` from anything but `main`.** A fix for a
  released version goes into `release/X.Y`.
- **Merging `main`, `production` or another `release/*` branch into a
  release branch,** directly or through a fix branch. Fix branches are cut
  from `release/X.Y` and carry only the fix; changes on `production` ship
  in its next minor release.
- **Merging a `release/*` branch into `main`.** A fix reaches `main`,
  and every other release line customers run that needs it, by
  `git cherry-pick -x`: one PR per target branch, each with the fix's
  Linear ticket key. Porting is part of the fix: it isn't done until
  every port has merged or the ticket says why a line doesn't need it.

The `release-flow / release-flow` check reports a wrong head branch on
PRs into `production` and `release/*`. It isn't required yet, so it
doesn't block a merge; it will once the ruleset change in
`paywhere-devops#120` is applied. It can't tell where a fix branch was cut
from. Full process: `paywhere-soc2/docs/procedures/change-management.md`,
Stage 2, steps 5–6.

## Org-wide headlines

These are promoted headlines — the canonical body of each rule lives in
the listed memory file. Read the canonical file if you need the full
context.

- **Never use PATs in paywhereb GitHub workflows.** Mint short-lived
  installation tokens from the `paywhere-automation` GitHub App via
  `actions/create-github-app-token@v1` instead. Full rule, App
  identifiers (App ID `3600994`, secrets `PAYWHERE_AUTOMATION_*`, install
  scope, permissions), and reference workflows:
  `paywhere-devops/.claude/memory/feedback_no_pats_use_paywhere_automation_app.md`.
- **Branch protection on paywhereb repos is IaC-managed in
  `paywhere-devops`.** Do not edit it via `gh api` or the GitHub UI —
  drift will get reverted. Paywhere deliberately does not use a blanket
  "require N approvers" rule. Full rule:
  `paywhere-ops-guide/.claude/memory/branch_protection_iac.md`.
- **The `paywhereb` org allows GitHub Actions to create PRs (as of
  2026-04-30).** Workflows can open PRs with `secrets.GITHUB_TOKEN`
  (permissions: `pull-requests: write, contents: write`). Same-actor
  self-approval is still blocked. Full context:
  `paywhere-ops-guide/.claude/memory/org_actions_pr_policy.md`.

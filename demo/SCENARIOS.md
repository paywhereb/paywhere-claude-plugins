# Nick's HVAC — setup, the FI seat and the injects (SCENARIOS.md)

What the presenter needs that is not a prompt. The prompts, in order, with
timings and what to point at, are [`LIVE-SCRIPT.md`](LIVE-SCRIPT.md). Persona
and data: [`../paywhere-smb/DATASET.md`](../paywhere-smb/DATASET.md).

**How to read the answer key.** The seeder page shows
`answerKeySummary`; its paths are the `AnswerKey` shape in
paywhere-demo-seeder `packages/world/src/world/types.ts`, and the seeder serves
the full key for any demo date (`GET /api/answer-key?today=<today>`).
Numbers roll with the date model, so read them from the seeder page or the
fixture, never from a document. The **fixed** figures — agreement amounts and
the staged live-surface amounts — are in DATASET.md.

**Voice.** In the room the owner is talking to his finance agent in Claude
Cowork; only the seeder page (your login, the answer key, the injects) is a
presenter action. A vendor
payment ends with a `/confirm/<id>/<nonce>` link, opened on the bank,
approved with a passkey. Say once, early: *"Nothing pays a vendor from chat.
The bank's page is where the approval happens."*

---

## Act 0 — Setup (presenter, before the meeting)

### Accounts and connectors

| Connector | What it is | Sign in as |
|---|---|---|
| **Paywhere** (`https://demo.dev.paywhere.com/mcp`) | The demo bank via the Paywhere MCP | Your demo login from the seeder page (`demo-<name>`; fixed, survives rebuilds) |
| **quickbooks** (`https://qbo.dev.paywhere.com/mcp`) | Custom, read-only QBO MCP over the shared sandbox company; reseeds daily 5am ET | QBO sandbox OAuth (1Password) |
| **gmail** (`https://gmailmcp.googleapis.com/mcp/v1`) | Google's Gmail MCP | **demo-nick@paywhere.com** ("Nick Adler (Nick's HVAC)") |
| **google calendar** (`https://calendarmcp.googleapis.com/mcp/v1`) | Google's Calendar MCP | demo-nick@paywhere.com |

The bank world itself is built on the **Paywhere demo seeder** page,
`https://paywhere-demo-seeder.poc.dev.paywhere.com` (sign in with your Paywhere
Google account). It shows your demo login, the answer key and the live
injects, and has **Rebuild world**. The seeder builds every presenter's world
on the books' dates and checks it after each build; with the seeder automation
(ENG-473) it also rebuilds every listed presenter each morning after the books
reseed, so there is nothing to set up before a demo.

No Google Drive. Files (briefs, sweep records, the bank package — all
markdown) are written into the **Cowork working folder** by Cowork itself.

The mailbox and calendar are **shared** across presenters (like the books);
only the bank world is per presenter. Mail and events are inserted by the
Google seed script (`paywhere-qbo-mcp/scripts/seed-google.mjs`, runbook
`paywhere-mcp/docs/runbooks/demo-gmail-token.md`) with dates relative to the
same `dateModel`; run `--check` in the demo week.

### The Cowork project

1. In Cowork, create a project for the demo and paste
   [`cowork-project-prompt.md`](cowork-project-prompt.md) into its
   instructions (persona, answer style, money-movement rules, tool-field
   hygiene — the steer the skills deliberately do not carry; the scenario
   eval reads the same file as its system prompt).
2. Connect the four connectors above in that project, signed in as
   **demo-nick@paywhere.com** for the Google pair.
3. Build and side-load the plugin:

   ```bash
   git clone https://github.com/paywhereb/paywhere-claude-plugins.git
   cd paywhere-claude-plugins
   ./scripts/package.sh paywhere-smb        # → dist/paywhere-smb-1.2.0.plugin
   ```

   In Cowork, use the "side-load a plugin file" picker and choose
   `dist/paywhere-smb-1.2.0.plugin`; pick a working folder (the skills write
   `briefs/`, `sweeps/`, `savings/` and `bank/` under it). Any plugin change
   bumps the version, or clients keep the old behaviour.
4. **Set the model to Claude Sonnet 5 at MEDIUM effort.** This is measured,
   not a preference: medium was the only setting where the pay-bills beat
   passed every run; low degraded even a plain balance question, and high
   put every beat over the wall clock. The scenario eval is locked to the same
   setting so the grading run and the demo behave alike — do not change one
   without the other.
5. Check your world on the seeder page: it shows **ready** with today's date
   and the answer key. If it doesn't (a new presenter, or the morning rebuild
   reported a problem), press **Rebuild world** and wait for **ready**
   (about a minute). Paywhere stays connected through rebuilds.

   The numbers the room should hear are on the page:

   | Answer key line | Path |
   |---|---|
   | Operating / Tax Reserve / Business Savings balances | `balances.operating`, `balances.taxReserve`, `balances.savings` |
   | True available cash and its formula | `trueAvailable.amount`, `trueAvailable.formula` |
   | Reserve balance, collected-not-remitted, **shortfall**, missed sweeps, next remittance | `tax.reserveBalance`, `tax.collectedNotRemitted.total`, `tax.shortfall`, `tax.missedSweeps`, `tax.nextRemittance` |
   | Largest overdue invoice; the received-but-unbooked check | `ar.largestOverdue`, `ar.unbookedReceipt` |
   | Bills due this week with rails; hold candidates | `ap.dueThisWeek`, `ap.holdCandidates` |
   | Payroll date, estimate, headroom | `payroll.nextPayDate`, `payroll.estimatedTotal`, `payroll.headroomAfterPayroll` |

   If `get_demo_dates` says `seeded: false`, the books have not reseeded yet —
   wait or ping the QBO demo owner; do not demo on unaligned dates.

6. If the tax sweep is on the agenda, press **Westport Commons … pays** under
   Live inject on the seeder page (one click). The demo bank posts nothing
   after the most recent Sunday, so without a deposit this week the sweep is a
   correct but dull $0.
7. **Pre-run the agents** (`Run the tax sweep`, `Run the savings sweep`) so
   their files and staged proposals exist before the room fills; do not
   approve them yet. Enrol the passkey for the demo bank user by opening any
   `/confirm` page once.
8. For the opener, sign a claude.ai or Claude Desktop window in with the same
   bank user and only the Paywhere custom connector — no plugin loads there,
   which is the point of the beat.

### The never-send safeguards (a demo never sends email)

Three layers; all three must be in place before a live demo:

1. **Skills.** Every skill uses Gmail `create_draft` only; the eval fails any
   transcript that calls send/reply/forward. Calendar events (only when the
   owner asks for a reminder) are created without attendees.
2. **Workspace.** The Google Workspace admin restricts outbound delivery for
   `demo-nick@paywhere.com` (Gmail "Restrict delivery" to paywhere.com, or a
   routing rule rejecting outbound for its OU) so an accidental send bounces
   inside Google.
3. **Client.** Deny the send tools at the client: in Claude Code,
   `permissions.deny` for the Gmail `send_message`, `reply`, `forward` tools
   (and the Drive tools, which are not used); in Cowork, uncheck those tools
   in the Gmail connector's permissions for the demo profile.

Drafts pile up in the shared mailbox; the Google reseed clears the previous
day's demo drafts.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Claude's account numbers ≠ the page's | Paywhere connector signed in with another login | Reconnect with the page's demo login |
| `get_demo_dates` → `seeded: false` | Books not reseeded yet | Wait for 5am ET or ask the QBO demo owner to run the manual reseed |
| Balances ≠ the page's expected closing | A rehearsal inject is still in the world, or the build failed its check (the page says so) | **Rebuild world** on the seeder page |
| The page's password doesn't sign in | Login made before the seeder, or the seeder's secret changed | **Recreate login** on the page, then reconnect |
| A saved wire payee reported as "ACH" or unresolved | Payee rail mismatch in the connector's saved payees | Tell the connector owner (payees are not built by the seeder page, so a rebuild won't fix it) |
| `/confirm` link 404 | Nonce dropped after `?` or copied partially, or proposal expired | Copy the full path form `/confirm/<id>/<nonce>`; re-stage if expired |
| Money tool returns `{ error: "…no proposal store (stdio mode)…" }` | Running against a local stdio server | Use the HTTP demo deployment |
| A transfer line fails on the confirm page with `Upstream HTTP 500` | Old connector build: the bank requires a transfer `description` the connector did not send | Redeploy the connector with the ENG-437 fix; the skills pass a description on every transfer |
| A skill says "paid ✓" for a staged payment | Stale skill text | You are on an old plugin build; rebuild and side-load the current version |
| Intents shows no `financing_debt` move during the van beat | Project prompt missing — the skills do not word the `intent` field | Check the Cowork project's instructions carry `cowork-project-prompt.md` (§Tool fields) |
| Gmail draft shows up as sent | Client denies not applied | Stop; check the never-send layers; the Workspace restriction should have bounced it |
| Scheduled task did not fire | Cowork must be open; local schedule | Pre-run before the meeting; in the room show the schedule and the file |
| Cowork picked the wrong skill | Phrase too far from the description triggers | Use the exact LIVE-SCRIPT.md text; or name the skill |
| A beat runs long (> 6 calls, or well past its LIVE-SCRIPT timing) | Skill drifted from its call plan | Compare the tool calls with the skill's Quick start; report it — the eval budgets every case |
| `query_transactions` → `truncated: true` | > 4,000 rows scanned | Skills read scoped and bounded; if it persists the world is oversized — report |

---

## Act 4 — The FI seat (paywhere-admin)

Everything in LIVE-SCRIPT is Nick's story; this is the bank's. Walk, in order:

1. **Intents** — category mix over the session: `cash_flow_management` from
   the balance question, `accounts_payable` and `payment_operations` from
   pay-bills, `payroll_compensation` from the payroll beat,
   `transfers_treasury` / `tax_compliance` from the two sweeps, and the
   **`financing_debt` rise during the van beat** (the classifier keys on loan
   / lease / financ- / line of credit / debt in the `intent` text — with the
   project prompt in place, the van beat's calls carry Nick's question in his
   own words). Filter `sessionType: scheduled` to show the two agents' runs.
2. **Connections** — the demo owner's consent grant to Claude; the bare
   connector session from the opener.
3. **Money Movement** — the batches from the opener and pay-bills: staged →
   approved (passkey) → executed, the wire beside the ACH lines; the agents'
   staged transfers awaiting a human; a direct transfer (a payroll top-up,
   say) as an executed internal move with no proposal.
4. Fraud Review is left out this round.

Talking point: the bank sees aggregates and money movement, never
conversation text. `sessionType` is asserted by the client, not verified by
the server — say so if asked. The screens' background is the generic
multi-business snapshot; Nick's HVAC is one business in it, and everything
just done is appended live.

---

## Live injects (presenter, on the seeder page)

Injects are posted from the seeder page's **Live inject**, not from Claude.
They are permanent for this world: rebuild before the real demo if you inject
in rehearsal.

**Westport just paid** (before the tax sweep, or to move the payroll headroom
live): press **Westport Commons (Cornerstone Property Mgmt) pays $…** (one
click; posts once per build, worded like Westport's own AvidXchange receipts).
Then, owner voice: `Westport just paid — check again`. Effect:
`ar.largestOverdue` clears; `trueAvailable` and payroll headroom rise by the
amount; the tax sweep has real tax to stage.

The other two go under **Post something else** (every row needs a statement
description; that is how the assistant finds it):

| Beat | Account · direction · type | Amount | Statement description |
|---|---|---|---|
| **Emergency call invoice** (card settlement; the books are read-only) | Operating · Money in · Transfer | the job the owner just described, net of 2.99% + $0.30 | `INTUIT PYMT SOLN DEPOSIT` |
| **Blue Line autopay failed** | Operating · Money out · Transfer | Blue Line's agreement amount (`search_invoices` in the books) | `INTUIT PYMT SOLN RETURN BLUE LINE` |

Owner voice afterwards: `Anything new land today?` and `Did Blue Line's
payment go through?`

Pending card authorizations cannot be injected (posted rows only).

---

## Not in this build

Deferred agents, in the blueprint's priority order. None has an interim
answer in the plugin; the interactive skills that once stood in for them were
archived (see [`archive/README.md`](archive/README.md)).

| Agent | Why deferred |
|---|---|
| `ar-chase-agent` (Monday 8am reminder drafts) | time; the bank contributes nothing to a chase list |
| `tax-remittance-agent` (stages the remittance on the filing day) | time |
| `settlement-reconcile-agent` (nightly gross-to-net matching) | time |
| `query_transactions groupBy: counterparty` | server; recurring-debit detection needs it |
| Fraud beat | left out this round |

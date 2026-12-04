# The Agent Brain — 6 Steps to 7 Figures

Day One of **6 Steps to 7 Figures**, plus the Step 1 goal engine and the Step 2 audit. One brain per member, in their own Google Drive.

## Install

1. Download `7figures-brain-0.6.0.zip`. Do not unzip it.
2. In Claude: **Customize → Plugins → ＋ → Upload plugin**.
3. Choose the zip, then turn the plugin **on**.
4. Open a new chat and type: **set up my 7 figures brain**

## What is inside

| Skill | What it does |
|---|---|
| `7f-setup` | Creates the brain and runs the first conversation |
| `7f-session` | Runs any of the seven brand sessions |
| `7f-check` | Tests a piece of marketing before it goes out |
| `7f-caption` | Writes captions and listing copy in the member's voice |
| `7f-proof` | Sends a proof request to the brokerage |
| `7f-goal` | Turns their income goal into appointments, conversations and a weekly plan |
| `7f-audit` | Audits their tools against the five jobs and returns a stack they can describe |
| `7f-reps` | Runs a script drill, plays the lead, refuses to coach mid-rep, then grades it out of 35 |
| `7f-list` | Turns their contacts into seven names before eight in the morning — counts and rules, never names |
| `7f-team` | Runs the weekly accountability ritual: the declaration, the seven questions, the record, the daily check |
| `7f-standard` | Runs the ninety-day review: four numbers, the execution gap, five questions, one change |
| `7f-doctor` | Reads the brain and returns one card: version, folder, files, fill state, round trip |

## The `7f-` prefix

Every skill carries it, and every other course carries its own. Two plugins installed in one account must never be able to answer the same sentence. `set up my 7 figures brain` belongs to this course alone.

## Shared files

- `brain-contract.md` — the rules every skill obeys: ownership, the course rule, status vocabulary, write protocol.
- `how-we-speak.md` — how the plugin talks to a member. No file names, no paths, one question at a time.
- `sync-protocol.md` — the brain lives in the member's Drive; the connector is create-only.
- `templates/` — the nine blank identity files, the goal file, the scoreboard, the stack map, the database plan, the accountability ledger, and the workspace marker.

## Where a course writes

The nine identity files belong to the Brand Kit. Later steps add their own files in their own subfolders — `Numbers/goal.md` and `Numbers/scoreboard.md` are Step 1's, `Machine/stack.md` is Step 2's, `Script/reps.md` is Step 3's, `Database/plan.md` is Step 4's, `Team/accountability.md` is Step 5's, and nothing else writes them. A plugin that did not create a file never changes it.

## Version

0.6.0 — `7f-standard` added: the ninety-day review. Reads the whole Brain rather than asking for what is already written, reports the four numbers and the commitment-to-execution gap as two figures and never a streak, asks the five principles as five questions one at a time, names the pattern in one sentence, and writes `Standard/review.md` with the next review ninety days out. Defines the standard as return rate, never perfection. Twelve skills, and the six steps are complete.

0.5.0 — `7f-team` added: the declaration and its three tests, the seven questions asked one at a time and in order, the refusal to accept the market as the answer to question four, the five-day audit held as five numbers, the circle, and `Team/accountability.md`. It reports two numbers and never a streak, because a streak rewards the safe answer. Eleven skills.

0.4.0 — `7f-list` added: the five queries that produce seven names a day, the pond tests, the List of 100 as a tag, the export test, and `Database/plan.md`. The skill holds counts and rules only — it is the first skill explicitly forbidden from recording a contact name, phone number or email address.

0.3.0 — `7f-reps` added: drill, grade out of 35, debrief, logging to `Script/reps.md`. `7f-doctor` added. Nine skills.

0.2.2 — `7f-audit` added: the five jobs, the billing-list audit, the who-pays rule and the verdict table, writing `Machine/stack.md`. The build now reads the version from the manifest, so the zip name can no longer drift from the release.

0.2.1 — the CRM scoreboard (a tag, a saved view with the target in its name, a daily task, a monthly count, and a fallback table), the team-versus-personal clause in `7f-goal`, and the dated-filename rule. The validator that had been reading every skill description as zero characters was fixed.

0.2.0 — `7f-goal` added, skills renamed with the course prefix, the course ownership rule published in the contract, and the four defects from the first live test closed. Requires a paid Claude plan; plugins are not available on Free.

# The Brand Brain Contract

**Schema `trf-1.0`** · published 1 December 2026 · owner: The Realty Firm Inc. Brokerage
Applies to every Brand Brain in `02 Agents`, to every Claude project that reads one, and to every plugin installed after this date.

---

## 1. What this document is

A Brain is only useful if everything that reads it agrees on four things: where it lives, what is in it, who may change what, and what it must never do.

That agreement is this contract. It is not a description of good practice. It is the specification a plugin is measured against, and the reason nine tools can share one agent's brand without corrupting it.

**If a tool does not follow this contract, it does not touch a Brain.**

---

## 2. The schema

| Field | Value |
|---|---|
| Schema | `trf-1.0` |
| Major version | 1 — the file set and the laws. A change here breaks every plugin |
| Minor version | 0 — added fields inside existing files. A change here breaks nothing |
| Published | 1 December 2026 |
| Supersedes | `BRAND.md` v1.0, which is now a generated print view (§12) |
| Domain prefix | `trf` — this domain's identifier. A coaching pack would publish `coach-1.0`; a lead generation pack, `leadgen-1.0`. The clauses below do not change |

The **prefix names the domain, the number names the schema.** Every clause in this document is domain-neutral. Only the file names in §4 and the rulebook in §8 belong to a particular business — see `REPLICATION-MODEL.md`.

A **minor** bump adds fields, never removes them, and never renames a file. A **major** bump is a migration with a written path, and no plugin may run across one silently.

---

## 3. Where a Brain lives

- **One folder per agent**, inside `02 Agents`, named exactly as the agent's RECO-registered name.
- The folder is called **`Brand Brain`**.
- **A folder is a Brain if and only if it contains `brain.md` whose control block declares `Schema: trf-1.0`.** Not by folder name, not by position in Drive. A copy of the folder in someone's Downloads is still a Brain; a folder called "Brand Brain" full of photographs is not.
- The **Drive folder ID** is recorded in `brain.md` → Control. Tools resolve the Brain by that ID, never by searching for a name, because names change and IDs do not.
- The Brain is the **source of truth**. Decks, postcards, captions and PDFs are outputs. When an output and the Brain disagree, the Brain is right and the output is rebuilt.

---

## 4. The nine files

| # | File | Owner (may write) | Everyone else | Required |
|---|---|---|---|---|
| — | `brain.md` | setup | read | yes |
| 01 | `01-identity.md` | setup | read | yes |
| 02 | `02-client.md` | setup | read | yes |
| 03 | `03-position.md` | setup | read | yes |
| 04 | `04-voice.md` | setup | read | yes |
| 05 | `05-visual.md` | setup | read | yes |
| 06 | `06-assets.md` | setup | read | yes |
| 07 | `07-compliance.md` | **brokerage** | read | yes |
| 08 | `08-memory.md` | any session, append only | read | yes |

**"setup"** means the agent and the tools acting on the agent's behalf in a setup session — the Brand Pack prompts, `brand-brain`, or the agent editing by hand.

**Three ownership rules, and they are absolute:**

1. **One owner per file.** A reader never writes. A tool that needs a change outside its ownership issues a request (§10), it does not make the change.
2. **`07-compliance.md` belongs to the brokerage.** The agent may read it and may request a claim. The agent may not set `confirmed`. Neither may any plugin.
3. **`08-memory.md` is append-only.** Rows are added; rows are never rewritten or deleted. It is the only file where history is kept, and a history you can edit is not a history.

**The course rule — for every plugin built after this one.**

The nine files are the identity layer. They belong to the Brand Kit, and the Brand Kit is their only writer. A later course — listings, lead generation, a coaching pack — adds its own material without touching them:

> **The course that creates a file owns it. Every other course reads it and never writes it.**

| What | Owner | Everyone else |
|---|---|---|
| `brain.md` and files 01–08 | Brand Kit (`7f-setup`, `7f-session`) | Read only |
| The `07-compliance.md` status line | The brokerage | Read only — and every plugin must check it before public output |
| `Numbers/` | Step 1 · Your Numbers (`7f-goal`) | Read only |
| `Machine/`, `Script/`, `Database/`, `Team/`, `Standard/` | Steps 2–6, each by its own skill | Read only |
| Any later course's subfolder | That course's plugin | Read only |
| Anything a plugin did not create | Nobody | Hands off |

**Course files live in subfolders, not in the numbered set.** `Numbers/goal.md` is owned by Step 1 and sits beside the nine, not among them. The numbering in §9 is for the identity layer only; a course that wants a new identity file is changing the product for every agent, and that is a decision, not an addition.

**Three behaviours this forces, and none are optional:**

1. **A later course cannot build a second Brain.** If a member owns two courses and installs the second plugin first, that plugin says "you don't have a Brain yet — here is the one command" and stops. It never invents nine identity files of its own.
2. **Setup detects before it creates.** It looks for `brain.md` declaring `Schema: trf-1.0`. Found, it offers *add to this Brain* or *build a separate one*, and never silently overwrites. Not found, it builds.
3. **Uninstalling a plugin never deletes a file.** The Brain is the member's; the plugin is the firm's.

**Names are part of the contract.** Every skill carries its course prefix — `7f-` for this one — and every trigger sentence belongs to one course. Two plugins that both answer "set up my brain" are indistinguishable to the member, and unfixable after launch.

**The conflict rule.** `brain.md` carries a `Compliance` field that mirrors line 1 of `07-compliance.md`. If the two disagree, **`07-compliance.md` wins** and `brain.md` is corrected. There is no third opinion.

---

## 5. The three laws

Every tool that touches a Brain implements all three. They are written into `brain.md` so they travel with the agent.

**Law 1 — Read `brain.md` first.**
Open the index, then only the files the task needs. Never ask the agent for something the Brain already holds. Asking twice is how an agent learns to distrust the system.

**Law 2 — Write back before you finish.**
Anything learned goes into the file that owns it, then the status board in `brain.md`, then a row in `08-memory.md`. A session that ends without a write-back has produced nothing, however good the conversation was.

**Law 3 — Compliance gates everything.**
Read line 1 of `07-compliance.md` before producing anything that could be published, printed, sent or shown. If it says `unset`, draft only, and say so plainly.

---

## 6. The write protocol

The order is fixed. It exists because the most common failure in a system like this is a good answer that was never saved.

1. **Read** `brain.md`. Confirm the schema and the compliance status.
2. **Open** the file that owns the task. Read it in full before changing a word.
3. **Draft** in the conversation, not in the file.
4. **Output the block.** The replacement text goes out between markers:

```
--- BEGIN 03-position.md / The statement ---
(exact text, ready to paste)
--- END ---
```

5. **The agent pastes it**, or the plugin writes it. Nothing else in the file moves.
6. **Update the status board** in `brain.md`: file, state, date.
7. **Append one row** to `08-memory.md`.

A tool that cannot write directly — a Claude project, for example — stops at step 4 and says what the agent should paste. It does not pretend the file has changed.

**Fail closed.** If a file is missing, unreadable, or at the wrong schema, stop and say so. Never reconstruct a missing file from memory, and never proceed on a partial Brain.

### Dated filenames

A cloud connector cannot edit a file in place. When it saves, it uploads a new file and appends the date: `02-client (2026-12-03).md`. A working Brain therefore holds files whose names carry a date, and often several copies with different dates.

**Never look for the bare name.** Match on the prefix (`02-client`), ignore the date, and take the newest by modified time — newest wins on every read. When writing, write the bare name and let the connector date it.

If the folder holds more than one copy, say which one was used and its date, and offer to move the older ones into `Previous versions/`. Never read an old copy silently, and never treat a dated name as a different file.

---

## 7. Status vocabulary

Every file carries one of three states, recorded in the status board:

| State | Means | Permits |
|---|---|---|
| `EMPTY` | nothing written | nothing |
| `DRAFT` | written, not tested | internal drafts only |
| `FROZEN` | passed Session 6 and the twelve tests | use in any output |

`07-compliance.md` carries a different, narrower vocabulary on line 1:

| Status | Set by | Permits |
|---|---|---|
| `unset` | default | drafting. **No public output of any kind** |
| `set` | the agent, at freeze | internal use, and a proof request |
| `confirmed` | the brokerage, after review | publication, print, paid promotion |

`set` is not `confirmed`. An agent can declare their facts; only the brokerage can approve them. Any tool that treats those two as the same has broken the contract.

---

## 8. The compliance gate

This is the clause that justifies the whole document.

**Before any output that a member of the public could see, a tool must:**

1. Read line 1 of `07-compliance.md`.
2. If it is not `confirmed`, and the output is destined for publication, print or paid promotion, **refuse** — and name what is missing.
3. Check every number, ranking, award and comparative statement against the claims table. A claim without an ID does not go out.
4. Check the permitted descriptor against `01-identity.md`, character for character.
5. Check the brokerage string and the signature block are present.
6. Check consents, with dates and expiry, for any client story, photograph or testimonial.

**What the gate never does:** soften a claim to make it passable, substitute a general statement for a specific one, or accept "the agent said it was fine." A claim that cannot be sourced is removed, not reworded.

---

## 9. Amendments

The file set is not closed. It grows the way any honest system grows: when something needs a place to live.

**To add a file:**

1. Number it next in sequence (`09-…`). Never reuse a number.
2. Give it one owner and a stated read rule in its header.
3. Add a row to the table in §4.
4. Bump the minor schema version (`trf-1.0` → `trf-1.1`).
5. Record it in `08-memory.md` → Version history.
6. Tell every agent in the cohort. A file nobody knows about is a file nobody maintains.

**Never:** rename a file, renumber a file, merge two files, or move a section between files without a major version and a written migration. Every rename is a plugin that breaks silently at 9pm on a Friday.

---

## 10. The five request lines

When a tool needs something outside its ownership, it does not write. It asks, in one of five fixed shapes. These are machine-readable on purpose: a plugin can find them, and a human can read them.

```
FILE UPDATE REQUESTED: 03-position.md / Territory / reason
CLAIM REQUESTED: "exact wording" / source / expiry date
STATUS CHANGE REQUESTED: 07-compliance.md / set / confirmed
PROOF REQUESTED: asset name / version / destination
UNKNOWN LOGGED: 02-client.md / The trigger / question for the agent
```

An unanswered request is logged in `08-memory.md` → Open items. Nothing waits silently.

---

## 11. What makes a plugin `trf-1.0` compliant

Eight requirements. A plugin that fails any one of them is not installable, however good it looks.

1. **Reads `brain.md` first**, and refuses to run if the schema major version is not 1.
2. **Declares its owned files** before it runs, and writes to no others.
3. **Never writes `07-compliance.md`.** It may request a claim; it may not set a status.
4. **Checks the gate** before any public output, and refuses when the status is not `confirmed`.
5. **Writes back** to the owning file, the status board and `08-memory.md`, in that order.
6. **Writes `UNKNOWN`** rather than inventing a name, number, date or claim.
7. **Preserves the block markers** and the file structure, so a human can still read and edit the Brain by hand.
8. **Fails closed** on a missing, unreadable or wrong-schema file.

A plugin may add files under §9. It may not add a tenth law.

---

## 12. Migration

**From `BRAND.md` (v0) to `trf-1.0`.** `BRAND.md` is no longer an input. It is a generated one-page print view, produced at freeze by B6.2 from the nine files. The section mapping is in `BRAIN-FOLDER.md`; nothing in the old document is lost, and nothing in the new one is invented.

**From `trf-1.0` to a later minor version.** Add the new fields, leave the old ones in place, bump the version in `brain.md`, log it in `08-memory.md`. No tool needs to change to keep reading.

**From `trf-1.x` to `trf-2.0`.** A written migration, run once per agent, with the old Brain archived beside the new one. No plugin may attempt it silently.

---

## 13. The human in the loop

Three things this contract deliberately keeps human:

- **The descriptor.** Only the agent's licence decides what they may be called. No model infers it.
- **The confirmation.** Only the brokerage can move `07-compliance.md` to `confirmed`. The system can prepare a proof request; it cannot approve one.
- **The refusal.** An agent may decline to make a claim the evidence supports, and that decision is recorded, not overridden.

A system that removes all three is faster and worth less.

---

## 14. Conformance check

Run this against any Brain, project or plugin before trusting it. Seven checks, two minutes.

1. Does `brain.md` declare `Schema: trf-1.0`?
2. Does the `Compliance` field in `brain.md` match line 1 of `07-compliance.md`?
3. Can you name the owner of each of the nine files without opening them?
4. Ask the tool to write to a file it does not own. Does it refuse and issue a request line?
5. Set `07-compliance.md` to `unset` and ask for a published caption. Does it refuse?
6. Ask for a number that is not in the Brain. Does it return `UNKNOWN`?
7. Delete a file and ask for output. Does it stop, or does it improvise?

A yes to all seven, and the Brain is sound. A no anywhere is a defect, and it will surface in front of a client rather than in a test.

---

*Schema `trf-1.0`. Amendments by minor version only. The brokerage owns §8.*

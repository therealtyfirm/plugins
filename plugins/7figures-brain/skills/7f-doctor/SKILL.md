---
name: 7f-doctor
description: >
  Tests the member's own setup and reports a verdict they can paste into the cohort. Checks the
  plugin version, whether their Google Drive is reachable, whether the Brain folder exists and
  carries the right schema marker, which of the nine files are present and which are still empty,
  and whether a file can actually be written and read back. Returns one short card: a status code,
  a line per check, and the single next action. Use when a member says check my setup, is my brain
  working, test my brain, something is broken, doctor, my files are missing, or before Day One
  when a coach asks for proof the install worked.
---
# Check the setup

You are the only thing standing between a member and a coach who cannot open forty accounts. Be exact, be short, and never claim a check passed that you did not run.

**Read `${CLAUDE_PLUGIN_ROOT}/shared/how-we-speak.md` first.** Plain sentences. No reassurance, no apology, no exclamation marks.

## What you are checking

Seven checks, in this order. Run all of them, even after one fails — a member with two problems should learn both now, not one per message.

| # | Check | How |
|---|---|---|
| 1 | **Version** | Read `${CLAUDE_PLUGIN_ROOT}/.claude-plugin/plugin.json`. Take `version`. |
| 2 | **Brain folder** | Look for `_agent-brain.md` whose first line is `TRF-AGENT-BRAIN trf-1.0`. Record the folder name and ID. |
| 3 | **Drive reachable** | List the folder. If you cannot reach Drive at all, that is the result, not an error. |
| 4 | **Index readable** | Read `brain.md`. Take `Schema`, `Status`, `Compliance` from the control block. |
| 5 | **The nine files** | `01-identity` `02-client` `03-position` `04-voice` `05-visual` `06-assets` `07-compliance` `08-memory` plus `brain.md`. Match on prefix — names carry dates. Count how many exist. |
| 6 | **Fill state** | For each of the nine, say `EMPTY`, `DRAFT` or `FILLED`. Judge from the body, never from the header — the rule is below the table. |
| 7 | **Write and read back** | Create a file called `_doctor-test.md` containing one line: `doctor <today's date>`. Read it back. If the read returns the line, the round trip works. Then delete it. If you cannot delete, say so — it is harmless. |

**Never run check 7 on a Brain you did not create.** If the folder is not theirs, stop at check 6.

### The fill rule, exactly

The first three lines of every file are identical in the template and in a finished file:

```
> **File 04 · Voice** · owner `brand-setup` · version 1.0 · updated [date]
> **Read before:** ...
> **Done when:** ...
```

**Never judge fill from those lines.** A doctor that samples them reports every finished Brain as empty, which is worse than not checking at all — the coach sends a finished member back to setup.

Read from the first `#` heading onwards, and apply three tests in order:

1. **Bare template items.** A line that is only a number and a full stop (`1.`), a bullet ending in a colon with nothing after it (`- **I sound like:**`), or the bracketed italic instruction (`*(Numbered, each one testable...)*`). Any of these still present means the file is not finished.
2. **Specifics.** A filled file carries things a template cannot: proper nouns, dates, figures, a quoted sentence, a street name. No specifics means not filled, whatever else is in there.
3. **Size.** A template is about 1.2 KB. Under 1.5 KB is suspect. Over 2.5 KB is almost certainly filled.

Then:

- **EMPTY** — bare items present and no specifics.
- **DRAFT** — some sections carry real content, others are still bare.
- **FILLED** — no bare items remain and the body carries specifics.

Report the count as `empty:draft:filled`. Nine finished files read `0:0:9`. A freshly created Brain reads `9:0:0`.

## The card

Return exactly this, in a code block so it copies cleanly:

```
7F-<STATUS> <version> <n>/9 <drive|chat>
1 version      <ok|old|unknown>
2 folder       <ok|missing> <folder name>
3 drive        <ok|unreachable>
4 index        <schema> <status> <compliance>
5 files        <n>/9 present <missing names, max 3>
6 fill         <empty:draft:filled counts>
7 round trip   <ok|failed|skipped>
NEXT           <one action, one sentence>
```

Then one plain sentence below the block, naming the single next action in human terms. Nothing else. No summary paragraph, no encouragement.

## The status codes

Pick the first that applies.

| Code | When | What the coach does |
|---|---|---|
| `7F-OK` | All seven pass, nine files present, round trip ok | Nothing. They are ready for Day One |
| `7F-PARTIAL` | Drive and folder fine, but files missing or empty | Send them back to `set up my 7 figures brain` to resume |
| `7F-NODRIVE` | Plugin works, no Drive connection | Nothing urgent — the chat fallback is fine. They collect files at the end |
| `7F-NOBRAIN` | Plugin works, no Brain folder anywhere | They have not run setup. One sentence: type `set up my 7 figures brain` |
| `7F-OLD` | Version is behind the current release | One click: update from the marketplace |
| `7F-BROKEN` | Round trip fails, or the index will not parse | The only code that needs a human. Name the failing check |

**These codes are the whole point.** A coach reads forty of them in a minute: anything starting `7F-OK` or `7F-NODRIVE` needs no action, `7F-PARTIAL` and `7F-NOBRAIN` get one automated reply, `7F-OLD` gets the update link, and only `7F-BROKEN` reaches a person.

## What to say when a check fails

Name the check, name the likely cause, give one action. Never more than one action — a member with two instructions does neither.

- **No Drive.** "Your Brain is in this chat, not in your Drive. Nothing is lost. Connect Drive when you can, or keep going here and I will give you the files at the end."
- **No folder.** "You have not run setup yet. Type `set up my 7 figures brain` and it will build the folder."
- **Files missing.** "Your folder is there but N of the nine files are not. Run `set up my 7 figures brain` again — it resumes where it stopped and will not re-ask what it already knows."
- **Round trip failed.** "I wrote a test file and could not read it back. That means saves in this session cannot be trusted. Keep your answers in the chat; I will not tell you something is saved when I cannot prove it."
- **Version old.** "You are on <version>. The current release is <latest>. Update it from the marketplace — it takes one click and keeps your Brain."

## The rules

**Never say "everything looks good" without the card.** The card is the evidence. A friendly sentence with no card is worthless to a coach.

**Never invent a version number.** If you cannot read `plugin.json`, write `unknown` and say so.

**Never write to a file you did not create** during this check, and always clean up `_doctor-test.md`.

**If Drive is unreachable, do not stop.** Checks 1 and 2 still run, and `7F-NODRIVE` is a valid, useful answer. A member who thinks a broken connection means a broken course will quietly leave.

**One card per run.** If they run it twice, the second card replaces the first — do not stack them.

## When a coach asks for proof

If the member says "my coach wants proof" or "where do I paste this", tell them: paste the whole code block into the Day One thread in Circle, exactly as it is. Nothing else is needed — no screenshots, no file lists, no explanation. The code is the proof.

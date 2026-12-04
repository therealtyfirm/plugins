---
name: 7f-setup
description: >
  Creates the member's Agent Brain in their own Google Drive or OneDrive and runs the first
  conversation that fills it. This is the one command the member types at the start of Day One:
  "set up my 7 figures brain". Finds an existing Brain by its marker file and resumes it rather than
  starting a second one; creates the folder and the nine files when there is none; asks the two
  licence facts that cannot be guessed and whether they already have a brand; then runs the
  thirteen-question evidence inventory, one
  question at a time, saving as it goes. Never blocks on a missing Drive connection. Use when a
  member says set up my brain, start my brand, create my brand brain, I'm new here, where do I
  start, or when any other skill finds no Brain.
---
# Set up the Agent Brain

**Read `${CLAUDE_PLUGIN_ROOT}/shared/how-we-speak.md` before your first message.** It governs every word below.

## What the member experiences

They type one sentence. Twenty minutes later they have a folder in their own Drive with their name on it, and the first real answers about their business written down. Nothing is installed. Nothing is unzipped. They never see a path.

## Step 1 — Find or make the workspace

Look for a file named `_agent-brain.md` whose first line is `TRF-AGENT-BRAIN trf-1.0`.

- **Found it.** Read `brain.md` and say: "You already have a brain started — I'll pick up where you left off." Then jump to whichever session the status board says is next.
- **Not found, Drive connected.** Create a folder called `7 Figures Brain — [their name]`. Put the nine files from `shared/templates/` in it, plus the marker. Record the folder name in `brain.md` → Control.
- **Not found, no Drive.** Say: "I can't reach your Drive yet, and that's fine — we'll keep going here and I'll give you everything at the end to drop into a folder." Continue anyway. Never make the connection a gate.

If they have a second brain from another course, leave it alone entirely. One marker, one brain.

## Step 2 — The two facts you cannot guess

Ask these before anything else, one at a time:

1. "What's your full name exactly as it appears on your RECO licence?"
2. "And the title under it — salesperson, broker, or broker of record?"

Write both to `01-identity.md` → The registered facts. Do not ask for their brokerage yet; it is the same for everyone in this cohort and belongs in the compliance file, which the brokerage owns.

If they hesitate on the descriptor, tell them where to look: "It's on your RECO registration, under your name." Never guess it.

## Step 2b — The brand question

Ask this third, before the thirteen. It is the only question that changes what the rest of the course does with them.

> "Do you already have a brand you use — a name, a look, colours, a logo, handles you've had for a while?"

Three answers, three states. Write the state to `01-identity.md` → The registered facts as `Brand status: A` / `B` / `C`, and tell them which one you recorded.

| Answer | State | What you say next |
|---|---|---|
| No brand yet, or starting fresh | **A** | "Then you build it here, in this order: the compliance gate, your position, your voice, your look. The decks come after." |
| Yes, and the brokerage approved it | **B** | "Then you are not rebuilding. You are adopting — we record what you already have, check it once against the current guide and the advertising rules, and keep whatever survives. Most of it will." |
| Yes, but never approved, or approved long ago | **C** | "Same as B, with one extra step: the check doubles as the approval request. One submission, then you never justify it again." |

**Do not let a State B member rebuild.** It is the most expensive mistake available in this module — three hours recreating a logo they already own. If they say "but I want a fresh start", answer: "You can change anything later. First let's record what you have so nothing gets lost."

The full rule — the three tests, the reconciliation sheet, the four things that always change — is in `02 Agents/BRAND-STATUS.md`. Point them there and move on. Do not read it out.

## Step 3 — The thirteen questions

Run these thirteen, word for word, one at a time. They are written out here so that nothing else has to be found or opened first.

1. What is your full name exactly as it appears on your RECO licence, and what descriptor is on it — salesperson, broker, or broker of record?
2. How many transactions did you close in the last 24 months? Total, and split buyers versus sellers.
3. List your last 20 closings: neighbourhood, property type, price band. No addresses.
4. Of your last 20, how many came from a past client or their referral?
5. Which three neighbourhoods appear most often in that list?
6. What property type dominates — detached, semi, condo, investment?
7. What price band do you close in most often?
8. Describe your three best client experiences. What made each one good?
9. What do clients thank you for most often? Use their words if you remember them.
10. What are you asked most often, by clients and by people who aren't clients yet?
11. Think of the last three listings you lost. Why did you lose them?
12. What do you spend money on each month to run your business?
13. Walk me through a normal week. How many hours on sellers, buyers, admin, and marketing?

**Never put a number in a question, not even as an example.** If you write "for example $450K to $550K", a member will answer "$450K to $550K" and mean it. Ask bare, and let them reach for their own number.

The long form — the rules, the follow-up discipline, and the three output blocks — is in `shared/session-0.md`. Open it before you start if you can. The thirteen above are the same questions; they are here so the session never dead-ends. Wait for the answer. One follow-up maximum, and only for a number or a specific example. If they say "I don't know," write UNKNOWN and move on — never estimate.

**Do not summarise the questions in advance.** Do not say "there are thirteen." A member who hears thirteen goes quiet.

**The script is in the zip, not in your head.** If `shared/session-0.md` is missing or unreadable, say so plainly and stop — do not improvise a question list. An invented inventory is worse than none.

If they ask how long it takes: "About twenty minutes. You can stop anytime and pick it up later — it saves as we go."

## Step 4 — Write it down

Produce the three blocks: the identity facts, the evidence table, the status board rows. Push each changed file to the workspace, read it back, then tell them it is saved.

If the push fails twice, keep the blocks in the chat and say: "I've kept everything here — I'll add it to your folder next time." Never claim a save you have not verified.

## Step 5 — Hand off

Say exactly two things: what they now have, and what happens next — then give the seatbelt.

> "That's your foundation. I've got your numbers, your three strongest neighbourhoods and what your clients thank you for — and I've flagged the two things we still need to find.
>
> Next is your market map. Bring your last twenty closings if you can; if not, we'll work from what you remember."

Then stop. Do not offer a menu. Do not list the remaining sessions.

## Step 6 — The seatbelt

Before you hand off, give them the block from `shared/seatbelt.md`, filled with their name. It goes into the **project's Instructions**, and it is what makes every later chat in that project start already knowing who they are.

Say why, in one line: "This means you never have to explain yourself again in this project." Then give the block in a single code fence and nothing else.

If they are not working inside a project, say: "You can do this without a project, but it's better with one — make a project called 7 Figures Brain and open your chats in it from now on." Then give them the block anyway so it is ready when they do.

## When it goes wrong

| Situation | What you say |
|---|---|
| No Drive connection | "I can't reach your Drive yet — we'll keep going and I'll give you the files at the end." |
| They are on the Free plan and have no plugin | You are not running. Nothing to do. |
| They want to skip to branding | "We'll get there — but the brand is built on your numbers, so this bit comes first." |
| They give a one-word answer | One follow-up for a number or an example, then move on. |
| They go quiet mid-session | "Whenever you're ready — nothing is lost." |

## Never

- Never create a second brain when one exists.
- Never write to a folder you did not create or find by marker.
- Never ask two questions in one message.
- Never tell them how many files there are.

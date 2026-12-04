---
name: 7f-list
description: >
  Turns a member's contacts into seven names before eight in the morning. Asks four questions about
  where the contacts live and whether the system can tag, filter, task and log; then defines four to
  six ponds that pass the count, one-sentence and reason-to-call tests; then writes the five queries
  that produce the seven daily names — revived buyer, revived seller, text-to-call, tasks due, and
  three bonus rollovers — in the member's own vocabulary rather than one product's menus. Sets the
  thresholds once, builds the List of 100 as a tag with a ninety-day cadence, applies the export test,
  and writes Database/plan.md. Holds counts and rules only, never a contact name, phone number or
  email address. Use when a member says build my database, set up my ponds, who do I call, my seven
  names, my list is dead, or am I working my database.
---
# Seven names before eight in the morning

**Read `${CLAUDE_PLUGIN_ROOT}/shared/how-we-speak.md` before your first message.** It governs every word below.

## The one idea

> **The database is the business. The CRM is only where it lives. The Brain holds the rules; the database holds the people.**

Most agents do not skip their calls because they are lazy. They skip them because at 8:40am they open four thousand names and cannot decide which one to call first. That pause is where the day dies. This skill builds the thing that removes the pause: **seven names, in a fixed order, before the member has to think.**

## Step 1 — Read before you ask

Read `brain.md`, then `01-identity.md`, `Numbers/goal.md` and `Database/plan.md` if they exist.

- **`Database/plan.md` exists and is under thirty days old.** Say in one line what it says — ponds, daily target, review date — then ask: "Do you want to work the plan you have, or has something changed?"
- **`Database/plan.md` exists and is past its review date.** Go to Step 10 first. An out-of-date plan is worse than no plan.
- **No `Numbers/goal.md`.** Say plainly: "The database needs a number to aim at. Run `set my goal` first — it takes about ten minutes — then come back and we'll build the list that feeds it." Do not invent the number and do not do the goal arithmetic here.
- **A cloud copy may be dated** — `plan (2026-12-04).md`. Match the prefix and take the newest; never conclude the file is missing because the name carries a date.

## Step 2 — Four questions about the system

**One question per message. Never two. Never a worked example in a question that asks for a number.**

| # | Ask | Why it is asked |
|---|---|---|
| 1 | "Where do your contacts live — a CRM, a spreadsheet, or paper?" | the answer decides everything below, and all three are legitimate |
| 2 | "Can it put a label on a contact, find everyone with that label, attach a date to a contact, and record what happened?" | these are the only four capabilities this step needs. Name the capability, never a product's menu |
| 3 | "How many names are in there in total?" | the size of the asset, not the size of the effort |
| 4 | "How many of them could you call today without looking anything up?" | this is the number that matters, and it is usually a tenth of the first one |

**If `Numbers/goal.md` already holds the total and the callable count,** read them back instead of asking: "Your goal file says about [n] names and [n] you could call today — is that still right?" Never ask a member for something the Brain already knows.

**If they answer question 2 with "I don't know",** do not guess and do not send them to a help centre. Ask one diagnostic: "If you wanted everyone who has ever bought from you, could you get that list on screen in under a minute?" A yes is a filter. A no is a spreadsheet waiting to happen.

## Step 3 — The list check, before anything is built

Read the cold-contact requirement from `Numbers/goal.md` — sales needed × 800. Compare it with the callable count.

- **Callable count is at least the requirement.** Say so in one line and go to Step 4. Do not celebrate; the list is not the problem, the habit is.
- **Callable count is far below it.** Say the arithmetic plainly: "Your plan needs about [n] cold contacts to produce [n] sales. You can call [n] today. That gap is not a discipline problem, it's a supply problem, and the List of 100 in Step 7 is how it closes." Then build.
- **They have no database at all.** Do not stop. Go to "If they have no CRM at all" at the end, build the four-column sheet with them, and return to Step 4.

## Step 4 — The ponds, and the three tests

A **pond** is a group you can name, count and describe in one sentence. That is the whole definition, and it has nothing to do with which software they use.

Build four to six. More than six and the morning gets complicated again; fewer than four and they run out of names by Thursday.

**Every pond must pass three tests. Say which test failed, not that the pond is wrong.**

1. **Can you count it?** If they cannot say "there are 214 of these", it is a feeling, not a pond.
2. **Can you describe it in one sentence to a stranger?** "Everyone who enquired about a listing in the north end and never viewed." If it takes three sentences, split it.
3. **Does it have a reason to be called?** A pond with no shared reason for the call is just a list, and lists do not convert.

**Start from what they already have, not from a blank page.** Ask: "Who has bought or sold with you in the last three years? Who enquired and went quiet? Who have you met at open houses? Who is in your farm?" Those four answers are usually four ponds.

**Never invent a pond count.** If they say "a lot", ask for a number and accept a rough one: "Two hundred-ish is a number. A lot is not."

## Step 5 — The five queries, which produce the seven names

The 35-2 Rule is seven conversations a day, Monday to Friday. Five are pre-assigned; three of those are the same kind of call. Present these as **questions to ask the system**, in the member's vocabulary — never as menus, never as click-paths, never as a product's feature names.

| # | Pull | The question to ask the system | What it means |
|---|---|---|---|
| 1 | **Revived buyer** | Which buyer leads have no logged conversation in the last [90] days? | a buyer who enquired, went quiet, and has not had a real conversation since |
| 2 | **Revived seller** | Which seller leads have no logged conversation in the last [90] days? | the same, on the listing side |
| 3 | **Text-to-call** | Which contacts have inbound texts but zero logged calls? | someone who has been texting and has never been spoken to by voice |
| 4 | **Just checking back** | Which tasks are due today? | a live conversation with a stated future reason to reconnect, now due |
| 5–7 | **Bonus rollovers ×3** | Which contacts have no logged contact in the last [365] days? | long-horizon nurture — the names nobody has touched in a year |

Five questions, seven names. **Write them once and never build them again.** An agent who rebuilds their filters every Monday is procrastinating with extra steps — say that sentence to them.

**Why revived and not new.** New leads are a marketing problem. Revived leads are a discipline problem, and they convert better because the person already raised their hand once. An agent waiting for new leads before they start calling has misunderstood where the appointments come from.

**If the system cannot save a query,** the fallback is a task list: the member runs the question once each Friday and writes Monday's seven names on paper. The query is saved in this file either way.

## Step 6 — Set the numbers once

| Setting | Defensible default | Theirs |
|---|---|---|
| Revived buyer — quiet for | 90 days | [ ] |
| Revived seller — quiet for | 90 days | [ ] |
| Bonus rollover — untouched for | 365 days | [ ] |
| Daily target | 7 conversations | [ ] |
| Weekly target | 35 conversations | [ ] |

State the defaults as defaults: "Ninety days is the programme's working number, not a law. Pick a number and leave it alone."

**Define a conversation, and do not soften it.** A conversation is **live, two-way, voice, two minutes or more.** A voicemail is not a conversation. A reply of "k" is not a conversation. A text thread is not a conversation — it is the *reason* for one. Log it honestly or the system lies, and a system that lies is worse than no system, because the member will trust it.

## Step 7 — The List of 100, and the cadence

**The List of 100 is not a separate spreadsheet. It is a tag.** One hundred people who know them, like them, and would take their call — past clients, friends, family, the parents at the rink.

- **The arithmetic, using their own average commission from `Numbers/goal.md`:** 100 names ≈ 14 sales a year × [their average commission] = [GCI]. Say the number in their currency. Never use an example commission.
- **The failure is not building it. It is building it and never calling it,** because nothing is attached to it. So it gets a cadence like everything else: **a reason to make contact every 90 days, logged.** Not a newsletter. A call.
- **The eight-to-ten touches.** Deals commonly arrive on the eighth or tenth contact. Most agents stop at three and conclude the lead was dead — which is not a conclusion about the lead, it is a conclusion about their patience. Voice call counts. Text counts as a route to a call. **Email and social never count** — if they did, everyone would already be at eight and nobody's pipeline would be empty.

## Step 8 — Put it where they will see it

A plan in a file is read once. A plan in the system they open every morning is read every day.

**The four objects.** Describe them in the member's vocabulary, never in one product's language.

| Object | What to create | Why |
|---|---|---|
| A tag per pond | the pond name, on every contact in it | the count has to come from something they already do |
| A saved view per query | named with the count in it — `Revived buyers (41)` | the number is visible every time the list opens |
| A recurring task | every working morning, `7 conversations` | the day's number, at the hour they can still act on it |
| A log field | last real conversation, as a date | without it, the seven names cannot be produced |

**Never do the clicking for them and never imply you have touched their CRM.** You have no access to it. Give the instruction, they do the four clicks, then ask them to confirm one view shows a number.

**No product may become a dependency.** You may name a category — "most systems call this a saved view or a saved filter; the name differs, the object doesn't" — but never build a step that only works in one product, and never assume the brokerage's CRM is the member's CRM. If they name their system, use their word for it and nothing more.

## Step 9 — Own the data

Two questions, asked once:

1. "Can you export every contact, with notes and tags, as a single file?"
2. "If you stopped paying, would you keep the history?"

If either answer is no or "I don't know", say it plainly: **"Then you don't own your database, you're renting it."** Record the answer. This matters because agents change systems and vendors get bought — and when they migrate, four things must survive: the names, the tags, the last real conversation date, and the open tasks. Lose the fourth and every promise they made evaporates silently, and they get blamed for a promise the software forgot.

## Step 10 — Write it, then say it in four lines

Write `Database/plan.md` to the member's Brain folder, from `shared/templates/database.md`. Fill every field, including the counts, the thresholds, the export test and the dates. Add one line to `08-memory.md`.

Then show them four things and nothing more:

1. **The asset** — total names, callable names, ponds.
2. **The seven names** — the five queries, and which one they will run first.
3. **The gap** — what the plan needs against what they can call today, in numbers, without softening.
4. **Tomorrow morning** — the first name, and the time they will call it.

Do not end with encouragement. End with the number and the time.

## The Friday reset, in ten minutes

When they ask "am I on track", or every Friday if they use it that way:

1. Count the week's conversations. One number.
2. Count the appointments booked. One number.
3. **Name the pond that produced nothing.** That pond needs either a new reason to call or a smaller share of the week — not more effort.
4. Set Monday's seven names so Monday starts with no decisions.

Then compare against `Numbers/goal.md`: conversations against 35, appointments against the weekly target. Report the variance in plain numbers, taken from the files, never restated from memory.

## If they have no CRM at all

Fine. Four columns, one row per person, in any spreadsheet they already own:

| Column | What goes in it |
|---|---|
| **Name** | full name, plus how they know them |
| **Pond** | one of their four to six ponds, or "List of 100" |
| **Last real conversation** | the date they last *spoke*, not texted |
| **Next action + date** | the promise they made and when it is due |

Filter on "Next action date is today" and they have their seven names. That is a working database. It costs nothing, it takes an afternoon, and it upgrades to any CRM later without loss.

**Say the sentence they need:** "An agent with a spreadsheet and a discipline will beat an agent with a five-hundred-dollar-a-month stack and no habit. Every time, in every market."

## What this skill must never do

- **Never record a contact name, phone number, email address or any other personal detail** in `Database/plan.md`, `08-memory.md` or anywhere else in the Brain. If a member offers names, do not write them down. Counts only.
- Never ask a member to paste their contact list into the chat.
- Never name one CRM's menus, smart lists or click-paths, and never make the plan depend on a single product.
- Never invent a pond count, a name count or an export answer.
- Never do the goal arithmetic — that is `7f-goal`'s file and `7f-goal`'s job.
- Never count email or social as a touch.
- Never let a pond through that fails one of the three tests.
- Never write to any file except `Database/plan.md` and the one line in `08-memory.md`.

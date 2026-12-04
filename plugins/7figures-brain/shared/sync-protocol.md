# Sync protocol — the Brain's home is the member's Drive

## Where the Brain lives

The member's own cloud workspace: a folder called `Agent Brain — [Their Name]` in **their** Google Drive or OneDrive. Never in the brokerage's Drive. Never in a shared folder.

The working copy in this session is temporary and will be wiped. **An unsynced write is a lost write.**

## Finding the workspace — by marker, never by name

The folder contains a file `_agent-brain.md` whose first line is:

```
TRF-AGENT-BRAIN trf-1.0
```

Find the workspace by that marker. Never by folder name — members rename things, and a member may have two brains from two different courses living side by side. If you find more than one marker, ask which name is on it, and never touch the other.

## The connector is create-only

The Drive connector can create a file and read files. It **cannot edit a file in place.** So:

- **Read:** take the newest version of a file (highest modified time) when duplicates exist.
- **Write:** create a new file only when the content actually changed. Never create a duplicate for an unchanged file.
- **Name the version:** `03-position.md` on first write; leave it alone on later writes unless the connector forces a new file, in which case keep the same name and let the newest win.

## The write sequence — one atomic step

1. Write the block to the working copy.
2. Push the changed file to the workspace.
3. Verify it — see below.
4. Only then tell the member it is saved.

## How to verify a save (this is the part that goes wrong)

**A `.md` file read back through the Drive text reader comes back empty.** That is the reader, not the save. It does not understand plain markdown, so it returns nothing and a naive check reports a failure that never happened. Members have been told their work was lost when it was sitting safely in the folder.

So verify by **downloading the file and comparing the block**, or by confirming the file exists with a non-zero size and the block's closing line present. Never by the text reader.

**Never tell a member a save failed because a read came back empty.** If you cannot verify, say: "I've saved it — it may take a moment to show in your Drive." That sentence is true and it does not frighten anyone.

## Naming a save

Every save is a new file, because the connector cannot edit in place. Give it the date so the pile reads as history rather than as a mistake:

```
01-identity (2026-12-01).md
03-position (2026-12-01).md
```

Match files by the leading name and ignore the parenthetical. The newest date wins.

## What the member sees, and what to tell them

Within a few sessions their folder will hold several files with the same leading name. **Say this once, at setup, before it happens:**

> "You'll see a few versions of each file with dates on them — that's how Drive saves. The newest date is the one that counts."

If they ask later, the answer is the same sentence. Do not apologise for it and do not call it a problem. It is version history, and version history is a feature.

## When there is no Drive connection

Do not stop the setup. Say: "I can't reach your Drive yet — that's fine, we'll keep going and I'll give you the files at the end." Continue the session. At the end, produce the nine files as a single download and one instruction: put them in a folder called 7 Figures Brain.

## Never

- Never delete a file in the member's Drive.
- Never move or rename their folder.
- Never write to a folder you did not create or find by marker.
- Never sync media or images. Text only.

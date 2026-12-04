# 7 Figures Brain

The Claude plugin marketplace for **6 Steps to 7 Figures** — The Realty Firm Inc. Brokerage, London, Ontario.

This repository exists so that members install the Agent Brain with a link instead of a file. There is nothing to download, unzip or keep track of, and updates arrive by themselves.

---

## For members

You do not need to understand anything on this page. You need one line, which your coach posts in the Day One thread.

1. Open Claude and sign in.
2. Click **Customize** in the sidebar, then **Plugins**.
3. Click **Add marketplace** and paste:

   ```
   github.com/therealtyfirm/7figures-brain
   ```

4. The plugin **7 Figures Brain** appears. Click **Install**.
5. Start a new chat and type `set up my 7 figures brain`.

To check it worked, type `check my setup`. You will get a short card ending in a code. Paste it in the Day One thread — that is how your coach knows you are ready without opening your account.

**Updates:** Claude checks the marketplace for new versions. If your coach says there is an update, open **Plugins**, find the marketplace, and click **Check for updates**. Your Brain is never affected — only the plugin changes.

---

## What is in here

| Path | What it is |
|---|---|
| `.claude-plugin/marketplace.json` | The marketplace catalogue. Lists one plugin and where to find it |
| `plugins/7figures-brain/` | The plugin itself — eight skills, the shared contract, and the nine file templates |

The plugin's own manifest is at `plugins/7figures-brain/.claude-plugin/plugin.json`, and its version number there is the version members see.

---

## For whoever maintains this

**One source of truth.** This repository is the plugin. If a change is not committed here, it does not exist. Never distribute a zip alongside it — a file in forty inboxes is forty versions.

**Every release bumps the version** in `plugins/7figures-brain/.claude-plugin/plugin.json`. Members on different versions produce different bugs, and the difference is invisible until something breaks.

**Test before announcing.** Install from this marketplace on a clean account, run `check my setup`, confirm `7F-OK`, then tell the cohort. A release that has not been through that is a rumour.

**The member's Brain is not in this repository.** Their nine files live in their own Google Drive, and nothing here can read or change them.

---

Maintained by The Realty Firm Inc. Brokerage for the 6 Steps to 7 Figures programme.

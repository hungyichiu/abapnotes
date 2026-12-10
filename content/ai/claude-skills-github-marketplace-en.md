---
title: "Moving 32 Claude skills into a private GitHub repo: syncing them everywhere with a plugin marketplace"
description: How I sync 32 custom Claude skills across devices by moving them into a private GitHub repo, grouped into 7 plugins and added to my claude.ai account as a plugin marketplace. Includes the repo layout, how company information stays out of GitHub, and sync tests. About an hour to set up.
keywords: [Claude skills, plugin marketplace, Claude Code, private GitHub repo, skill sync, Agent Skills]
tags: [AI, Claude-Code, GitHub]
created: 2026-12-12
status: evergreen
area: public
publish: true
source:
  - "[[工具-AI-skill改用GitHub同步]]"
---

By Chris Chiu, SAP ABAP developer. Published 2026-12-12. 中文版：[[claude-skills-github-marketplace|把 32 支 Claude skill 搬進 private GitHub repo]]

## TL;DR

I moved 32 Claude skills I wrote into a private GitHub repo, grouped them into 7 plugins, and added the repo to my claude.ai personal account as a plugin marketplace.
It took about an hour from reading the official docs to seeing all 7 plugins in my account.
Editing a skill is now: open a PR, merge, start a new chat.
Every change has a history, and company information stays out of GitHub.

**Three terms first.**
A skill is a set of instructions for Claude: a folder with a `SKILL.md` file. A plugin bundles several skills. A marketplace is where plugins live; once you add it to your account, its plugins become available.

## Scope

- A claude.ai personal account plus a private repo on github.com.
- Claude Code needs v2.1.273 or later and a claude.ai login; it syncs plugins in the background at startup (official docs). On my laptop (Claude Code 2.1.345), all 7 plugins and 32 skills showed up on their own.
- Limits: 5,000 files and 200 MB per plugin; up to 25 marketplaces you add yourself (official docs).
- Not yet verified: whether chats that are already open switch to the new version. The docs say plugins load when a new session starts, so I start a new chat.

## What was wrong with the old setup?

The old setup had four problems: sync errors, rate limits on edits, no version history, and scattered company information.
I kept my skills directly on my claude.ai account, and Claude Code on my laptop synced them from there.

1. **Sync moved every skill to the trash.** One morning, Claude Code's auto-sync on my laptop moved all 32 of my skills into `.trash/`. I only noticed the next day when I went to sync. My first reaction: what the hell XDDD. I still don't know why it happened.
2. **Editing was rate-limited.** Each edit made through a claude.ai chat meant saving a confirmation card, and a few batches in a row hit a limit. One review round in early December took 12 cards in four batches over two-plus hours.
3. **No version history.** Every edit overwrote the previous one.
4. **Company information was scattered.** Company reference files sat in 8 skills, and 3 of the 9 files were identical.

I had wanted to manage skills in GitHub for about a month. The laptop incident told me it was time.

## How is the repo structured?

Skills are grouped by purpose into families, one plugin per family, and each skill sits inside its plugin's `skills/` folder.
The names below are placeholders:

```text
my-skills/
├── .claude-plugin/
│   └── marketplace.json
├── .gitignore
└── plugins/
    ├── my-abap/
    │   ├── .claude-plugin/plugin.json
    │   └── skills/
    │       ├── abap-review/SKILL.md
    │       └── ...
    ├── my-writing/
    └── ... (7 in total)
```

`marketplace.json` lists each plugin and its path (excerpt). I use the description to list the skills in each family, which makes them easier to find later:

```json
{
  "name": "my-skills",
  "description": "My own skills, source of truth",
  "owner": { "name": "your-name" },
  "plugins": [
    {
      "name": "my-abap",
      "source": "./plugins/my-abap",
      "description": "ABAP development: abap-review, abap-verify, ..."
    },
    {
      "name": "my-writing",
      "source": "./plugins/my-writing",
      "description": "Writing: zh-no-ai-slop, ..."
    }
  ]
}
```

A few decisions:

1. **One plugin per family.** The 7 plugins cover ABAP development, SAP troubleshooting, notes, file conversion, visuals, writing, and misc. Too many plugins makes the list in the account long; one plugin for everything makes it impossible to turn off a single group.
2. **No version field.** The commit is the version.
3. **Skill names gain a plugin prefix.** `abap-review` becomes `my-abap:abap-review`. The content stays the same, but the original skills on the account need to be turned off so each skill does not appear twice.

## How do you add it to claude.ai?

Once the repo exists, add it as a marketplace on the claude.ai Plugins page. Four steps:

1. Create a private repo on GitHub with the structure above.
2. On claude.ai, open the Plugins page and choose Add › Add marketplace (top right), then pick the repo.
3. Turn on "Sync automatically" for that marketplace.
4. Start a new chat; the skills show up as `plugin:skill`.

![[claude-plugins-add-marketplace.webp|The claude.ai Plugins page with the Add menu open, showing Upload plugin, Create a plugin, Add marketplace and Manage marketplaces]]

Figure 1: the Add menu at the top right of the Plugins page. Add marketplace is in the lower half; to manage a marketplace or sync it by hand later, go to Manage marketplaces.

I started with a single skill, confirmed a new chat could see it, then moved the other 31.

## Where does company information go?

It stays out of GitHub.
The repo is private, but it still lives under a personal account, and I did not want company details such as system clients or naming rules stored in one more place.

How:

1. The company reference files that 8 skills carried were merged into one skill that exists only on my claude.ai account, split into 7 sections.
2. Skills in the repo now say: "If that skill is available, read section X; otherwise ask the user."
3. `.gitignore` blocks the company file names as a second guard (the second line also catches files that are not .md):

```gitignore
company-*.md
**/references/company-*
```

I tested this in a new chat with a question that needs company environment details. The answer loaded the account skill and was correct.
The screen did not show whether the plugin skill loaded too, so I can confirm the result but not which path the model took.

## How fast does it sync after a merge?

Normally it syncs almost right after the merge; right after adding the marketplace, you may need to press sync once.

1. After the first merge, nothing had updated two minutes later. I pressed sync on the Plugins page and it updated right away.
2. On a second test, I kept the GitHub merge page and Claude's marketplace screen side by side. As soon as I clicked merge, the marketplace screen updated almost immediately.

My guess is that the first delay came from the marketplace having just been added; I have not verified that.

## What does this cost?

The cost is that every edit goes through a PR; in return I get version history and no rate limit.
Before starting, I listed three objections. Here is how each was handled:

| Objection | How it was handled |
|---|---|
| Company information in one more place | It stays out of GitHub, in one account-only skill |
| Every edit now needs a PR | Accepted; in return I get history and no rate limit |
| If sync breaks, all 32 skills disappear | The original account skills are only turned off, not deleted, as a fallback |

## If you want to try this

1. Test with one skill first; once a new chat can see it, move the rest.
2. Keep company or client information out of the repo, and add `.gitignore` as a second guard.
3. Turn off the original skills of the same name on your account, or each one shows up twice; also remove skills you placed by hand on machines running Claude Code.
4. If nothing updates after a merge, press sync on the Plugins page.
5. After editing a skill, start a new chat instead of testing in an old one.

I have turned off all the account skills; the copies I placed by hand on my laptop are still there.

## FAQ

### What is a Claude plugin marketplace?

A Claude plugin marketplace is a source of plugins, such as a GitHub repo. Once added to a claude.ai account, its skills are available in chat, Cowork and Claude Code (official docs).

### Does the repo have to be public?

No. A private repo on github.com works; mine is private.

### How soon does an edit take effect?

Usually right after the merge. Chats that are already open may keep the old version, so start a new chat.

### Does Claude Code get the plugins too?

Yes, with v2.1.273 or later and a claude.ai login (official docs). On Claude Code 2.1.345, all 7 plugins showed up on their own.

## References

- [Plugins overview](https://claude.com/docs/plugins/overview)
- [Platform support and limits](https://claude.com/docs/plugins/platform-support.md)
- [Loading plugins in Claude Code](https://code.claude.com/docs/en/plugins/loading)

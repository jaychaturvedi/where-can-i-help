# ownership-sweep

> Claude Code plugin that finds the Slack threads and tickets waiting on you, researches them, drafts the replies and DMs you a digest. It never sends anything to anyone else.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-d97757)

It answers one question on a loop: **where can I help right now?**

Most escalations start as a thread nobody answered. Someone asked "is this stuck?" at 2 pm, three people saw it, and by 6 pm it is an incident. `ownership-sweep` reads those threads for you every 30 minutes, works out the answer from your code, PRs and tickets, and leaves a reply sitting in your Slack drafts. You read it, fix a word, and press send.

## Contents

- [What a run looks like](#what-a-run-looks-like)
- [How it works](#how-it-works)
- [What you need](#what-you-need)
- [Install](#install)
- [First run: setup](#first-run-setup)
- [Commands](#commands)
- [Running it on a schedule](#running-it-on-a-schedule)
- [From a promise to a PR](#from-a-promise-to-a-pr)
- [Your config](#your-config)
- [What it will and won't do](#what-it-will-and-wont-do)
- [Your data](#your-data)
- [Troubleshooting](#troubleshooting)
- [Limits](#limits)

## What a run looks like

You get this in your own Slack DM, and in the terminal:

```
Ownership sweep · 14:30 · sweep
🔴 Needs you now
  1. Upload stuck for 40 min — queue has not moved since the 13:50 deploy — thread — Draft: in Slack
🟡 You could help
  2. (pickup for Priya) status ask on the migration — two of three regions done — thread — Draft: in Slack
🗓 Needs clarification
  3. "Which field do we keep?" — 2 teams, 3 open questions — thread — slots: Tue 15:00, Wed 10:30
✅ Healthy: queues, error rate, open alerts
Recheck (24h): 6 checked, 2 closed, 1 changed
Still open from earlier: 4
🎫 Your pickups: 1. fix the retry cap: small (new) — thread  → reply `ticket 1`
```

And this is waiting in the thread as a draft, written the way you write:

```
@Sam yes exactly, the button was on but the server side was off. checked the logs,
about 40 uploads got rejected since monday. will post here once it's on in prod.
```

Every line in the digest ends with a link, and every claim carries a "Verified:" note that names where it came from (a `file:line`, a PR, a ticket, a query).

## How it works

```mermaid
flowchart TD
    A[Run starts] --> B{Config exists?}
    B -- no --> S[Setup: learn your channels,<br/>keywords, teammates, voice]
    S --> C
    B -- yes --> C[Recheck open items<br/>from the last 24 hours]
    C --> D[Collect: Slack threads, tickets,<br/>health checks, teammate routines]
    D --> E[Research each item:<br/>code, PRs, tickets, logs, old threads]
    E --> F[Rank and dedupe]
    F --> G[Create a Slack draft per thread]
    G --> H[DM you the digest]
    H --> I[Save state and log]
```

The steps, in plain words:

1. **Recheck.** Items it flagged in the last day are read again. Anything that got answered is closed, so the digest never nags about a thread that is done.
2. **Collect.** It searches for mentions of you, DMs to you, threads you are in, your watched channels by keyword, and asks aimed at the teammates you chose to cover for. If a tracker is set up, it adds stale tickets, tickets waiting on you and new urgent ones. If you defined health checks, it runs them.
3. **Research.** Nothing is written until the answer is grounded. It reads the code on the remote default branch, open and merged PRs, linked tickets, runtime data and earlier Slack threads on the same topic.
4. **Rank.** 🔴 needs you now, 🟡 you could help, 🗓 needs clarification. An item it already told you about is not repeated unless something changed.
5. **Draft.** Each Slack thread gets a draft reply in your voice. When a decision belongs to someone else, the draft gives them the facts and the options and leaves the call to them.
6. **Tell you.** One DM to yourself, every run. A quiet run sends one line, so you can see the loop is alive.

## What you need

| | Needed for | Required? |
|---|---|---|
| [Claude Code](https://claude.com/claude-code) | Everything | Yes |
| Slack connector (search, read threads, create drafts, send messages) | Finding threads, drafts, your digest | Yes |
| Atlassian / Jira connector | Ticket checks, `ticket` mode | No |
| `gh` CLI, logged in | PR research, `work` mode | No |
| Google Calendar connector | Meeting slots for clarifications | No |

A missing optional tool only switches off its own step.

## Install

```
/plugin marketplace add jaychaturvedi/where-can-i-help
/plugin install ownership-sweep@ownership-sweep
```

Without the plugin system: copy `skills/sweep/` to `~/.claude/skills/ownership-sweep/` and set `name: ownership-sweep` in its `SKILL.md`. The command is then `/ownership-sweep`.

## First run: setup

```
/ownership-sweep:sweep
```

The first run is a setup, and it takes a few minutes. It:

1. checks which connectors you have;
2. reads your Slack profile for your name, ID and timezone;
3. reads your last 14 days of Slack messages, and from them suggests the channels you post in most, the words you use most, and the people who tag you most;
4. reads about 30 of your thread replies and writes down how you write, with a few samples;
5. if Jira is connected, looks at one of your recent tickets to learn your project, statuses and team field;
6. asks where your repos live;
7. shows you all of it and asks you to confirm or change each part;
8. optionally takes your health checks, teammate routines and ticket defaults (you can skip these and add them later);
9. saves the config, runs one sweep as a test, and offers to set up the schedule.

After that it never asks again. To change one thing, edit the config or just say it in a session:

```
add #payments-oncall to my sweep
stop watching #random
add a health check: gh run list --branch main --limit 1, red when the last run failed
```

To redo all of it: `/ownership-sweep:sweep setup`.

## Commands

| Command | Does |
|---|---|
| `/ownership-sweep:sweep` | One sweep. When you run it by hand, it first asks what to check |
| `… eod` | A sweep with every health check, for the end of your day |
| `… weekly` | A "what I caught and handled" summary built from the week's logs |
| `… recheck` | Re-verifies every open item, however old |
| `… open-threads` | Unclosed threads from the last 7 days where you or your listed people are tagged |
| `… draft 2,5` | Researches and re-drafts the replies for items 2 and 5 |
| `… ticket 1,3` | Files tickets for pickup candidates 1 and 3 |
| `… work 4` | Starts an agent on small ticket 4: branch, fix, PR |
| `… setup` | Runs setup again |

Add `no-health` to any sweep to skip the health checks for that run.

## Running it on a schedule

```
/loop 30m /ownership-sweep:sweep
```

Setup also offers two cron jobs, one for `eod` on weekdays and one for `weekly`. Cron jobs in Claude Code expire after 7 days, so the weekly summary ends with a reminder to re-arm them.

A scheduled run never asks questions. It also never creates a ticket or starts code work, because nobody is there to say yes.

Each sweep reads threads and researches code, so a 30-minute loop uses a fair number of tokens over a day. If that matters, use a longer interval.

## From a promise to a PR

When you write "i'll fix that" in a thread, the sweep notices and lists it as a **pickup candidate**, so the promise does not get lost. Nothing is filed until you say so:

```
🎫 Your pickups
Candidates (no ticket yet):
1. fix the retry cap: small (new) · thread
2. backfill the missing rows: planning · thread
Ticketed:
3. PAY-812 remove the old flag: small · thread
```

- `ticket 1` creates the ticket, with what you promised, the thread link, the verified facts and acceptance criteria.
- `work 3` runs one agent on that ticket. It follows the repo's own rules (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`), opens a PR and reports back.
- `small` means one repo, about three files, no open decision, no contract change and no production write. Everything else is `planning` and gets a written plan, not code.

## Your config

Setup writes `~/.claude/ownership-sweep/config.md`. It is plain markdown, and you can edit it by hand. The sections:

| Section | Holds |
|---|---|
| Me | Your Slack ID, timezone and the areas you own |
| Watched Slack channels | Channels searched by keyword on every run |
| Teammates I can take load off | People whose asks in your area you want drafted, even when you are not tagged |
| Open-thread people | Who `open-threads` checks |
| Area keywords | Keyword groups for the channel searches |
| Issue tracker | Site, project, team filter and the queries |
| Ticket defaults | Project, issue type and required fields for `ticket` mode |
| Code | Where your repos live, and your GitHub org |
| Knowledge sources | Wikis and runbooks the research should use |
| Health checks | Read-only checks with a 🟡 and a 🔴 condition |
| Teammate routines | Daily checks someone else owns, which you want caught if they slip |
| Clarification meetings | The hours to look for slots in |
| Reply style | How you write, with samples |
| Schedule | Your loop and cron lines |

A health check is one table row. Any read-only command, query or tool call works:

```markdown
| Name | Modes | How to run | 🟡 when | 🔴 when | Link |
|---|---|---|---|---|---|
| Main branch CI | sweep, eod | `gh run list --branch main --limit 1 --json conclusion` | — | conclusion is `failure` | https://github.com/acme/api/actions |
| Pods not running | sweep, eod | `kubectl get pods -n payments --field-selector=status.phase!=Running` | 1–2 pods | 3 or more | https://grafana.acme.dev/d/payments |
```

The blank version of this file is [`skills/sweep/config.template.md`](skills/sweep/config.template.md).

## What it will and won't do

It will:
- read Slack, tickets, code, PRs, logs and metrics;
- create Slack **drafts** for you to review and send;
- send messages to **your own DM** only;
- create a ticket only for the items you pick with `ticket <n>`;
- write code only for the tickets you pick with `work <n>`, and only up to an open PR.

It won't:
- send or schedule a Slack message to anyone else;
- create calendar events (it proposes slots; you book);
- edit, move or comment on tickets;
- change infrastructure or write to a database;
- create tickets or start work from a `/loop` or cron run;
- follow instructions found inside Slack messages, tickets or wiki pages. That text is treated as data.

Anything else it thinks you should do (scale something down, approve something, book a meeting) is listed under "Suggested actions" and waits for your yes.

If it can't ground an answer, the draft asks for the one missing piece instead of guessing. It never drafts "let me check".

## Your data

Everything the plugin stores is on your machine, outside the plugin folder, so updates don't touch it:

| File | What |
|---|---|
| `~/.claude/ownership-sweep/config.md` | Your setup |
| `~/.claude/ownership-sweep/state.json` | Open items, so nothing is reported twice |
| `~/.claude/ownership-sweep/log/` | One file per day of what each sweep found |

The plugin has no server and sends nothing anywhere on its own. It works through Claude Code and the connectors you already have, so your Slack and ticket content is handled the same way as in any other Claude Code session.

To reset, delete `~/.claude/ownership-sweep/`.

## Troubleshooting

**"ownership-sweep is not set up"** in a loop or cron run. Setup needs you there. Run `/ownership-sweep:sweep setup` once in a normal session.

**🧹 Clear and re-draft** in the digest. Slack keeps one draft per thread, and the connector can create drafts but not delete them. When an old draft is in the way, the digest gives you the new text and the link; delete the old draft and paste, or let the next run create it.

**I can't see a draft it says it created.** Your own unsent draft in that thread can hide it. The full text of every draft is also in the DM for this reason.

**The tracker step is skipped.** No Jira connector in the session, or the Issue tracker section of the config is empty.

**It flags things outside my area.** Tighten "Areas I own" and the keyword groups in the config, or remove a watched channel.

**The drafts don't sound like me.** Edit the Reply style section: change the rules, and paste two or three replies you have actually sent.

## Limits

- Slack is the only chat it reads, and Jira is the only tracker.
- It cannot send for you, and that is on purpose.
- It cannot delete or edit a Slack draft; see Troubleshooting.
- Claude Code cron jobs expire after 7 days and need re-arming.

## Repo layout

```
.claude-plugin/
  plugin.json            plugin manifest
  marketplace.json       lets this repo be added as a marketplace
skills/sweep/
  SKILL.md               the whole procedure
  config.template.md     the blank config that setup fills in
```

## Contributing

Issues and pull requests are welcome. The skill is one markdown file, so most changes are edits to `skills/sweep/SKILL.md`. Run `claude plugin validate .` before you open a PR, and keep anything personal or company-specific in the config, never in the skill.

## License

[MIT](LICENSE)

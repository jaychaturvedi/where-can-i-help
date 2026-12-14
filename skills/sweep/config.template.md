# ownership-sweep config

Setup wrote this file. Edit it freely; the skill reads it on every run. Lines in *italics* are examples, not values.

## Me
- Name: TODO(setup)
- Slack user ID: TODO(setup) *(for example `U0123ABCD`; the digest is sent to this ID's own DM)*
- Timezone: TODO(setup) *(an IANA name, for example `Europe/Berlin`)*
- Role and goal: *(one line, for example "backend engineer on Payments; wants to unblock people fast")*
- Areas I own or can help with: TODO(setup) *(services, features, pipelines, customers)*

## Watched Slack channels
| Channel | ID | Why |
|---|---|---|

## Teammates I can take load off
Threads where these people are tagged with an ask in my area are pickup candidates, even if I'm not tagged.

| Person | Slack ID | Role (to me) |
|---|---|---|

Rules for these (the skill enforces them):
- **When to pick one up:** only when I can add real facts or a fix, such as status, root cause, data or the code path. Investigate first. Never draft a "let me check".
- **Always draft:** if a listed teammate is tagged on an ask in my area, research it and write a full draft reply, even though the ask isn't addressed to me. For decisions, priorities, staffing or approvals, the draft gives the verified facts and options and leaves the call to them ("<Name>, your call").
- **Tone:** helpful, not taking over, in my own voice.
- **Timing:** skip only if they (or someone else) already answered the ask.

## Open-thread people (used by `open-threads` mode)
| Person | Slack ID | Notes (out-of-office dates, what I cover) |
|---|---|---|

## Area keywords (OR'd within a group; searched per watched channel)
- Area: *(for example `checkout`, `refund`, `ledger`)*
- Incidents: `P0`, `P1`, `escalat`, `down`, `failing`, `broken`, `outage`, `urgent`, `blocked`, `blocker`
- Env: `staging`, `prod`

## Issue tracker
Leave this section empty to skip the tracker step.

- Tracker: *(Jira)*
- Site / cloud ID: *(for example `yourcompany.atlassian.net`)*
- Project key: *(for example `PAY`)*
- Team filter: *(a JQL fragment that selects my team's tickets, for example `"Team" = "Payments"`)*
- Waiting-on-me statuses: *(for example `"In Review", "Ready for Testing"`)*

Queries (`<team filter>` and `<statuses>` are the values above):
- **My stale tickets:**
  `assignee = currentUser() AND statusCategory != Done AND status != Backlog AND updated <= -3d ORDER BY updated ASC`
- **Waiting on me:**
  `assignee = currentUser() AND status in (<statuses>) AND updated <= -1d ORDER BY updated ASC`
- **New urgent or blocking in my team:**
  `<team filter> AND statusCategory != Done AND (priority in (Highest, High) OR issueLinkType = blocks) AND created >= -1d ORDER BY priority DESC, created DESC`
- **Unassigned urgent in my team (`eod` only; pickup candidates):**
  `<team filter> AND assignee IS EMPTY AND statusCategory != Done AND priority in (Highest, High) AND created >= -7d ORDER BY priority DESC, created DESC`

## Ticket defaults (used by `ticket` mode)
- Project: 
- Issue types: `Bug` for a defect, otherwise `Task`
- Summary prefix: *(optional, for example `[Payments]`)*
- Assignee account ID: 
- Required custom fields: *(field ID = value, one per line; Setup reads these from the tracker)*

## Code
- Repo roots: TODO(setup) *(folders that hold my repos, for example `~/code/payments`)*
- GitHub org: *(for `gh search prs --owner`)*

## Knowledge sources
Wikis, runbooks, on-call docs or other skills the research should use. One per line, with what it answers.

## Health checks
Leave the table empty to skip the health step. Every check must be read-only.

| Name | Modes (`sweep`, `eod`) | How to run (command, query or tool call) | 🟡 when | 🔴 when | Link (dashboard or console) |
|---|---|---|---|---|---|

Known noise (alerts and findings not to report):

## Teammate routines (escalation-risk watch)
| Owner | Routine | Due by (my timezone) | Done-signal | Read-only check I can run |
|---|---|---|---|---|

## Clarification meetings
- Slot search: 30 min, the next 2 working days, within *(hours in my timezone that overlap with the people I meet)*
- Stakeholder directory: *(a wiki page or doc that maps teams to people; optional)*

## Reply style
How I write in Slack. Setup fills this from my own recent replies.

- Rules: *(for example "short, lowercase, no greetings, answer first")*
- Samples:

## Schedule (re-arm weekly; cron jobs expire after 7 days)
- `/loop 30m /ownership-sweep:sweep`
- End of day: `CronCreate "<min> <hour> * * 1-5" "/ownership-sweep:sweep eod"`
- Weekly: `CronCreate "<min> <hour> * * 5" "/ownership-sweep:sweep weekly"`

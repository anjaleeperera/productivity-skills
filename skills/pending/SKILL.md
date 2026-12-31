---
name: pending
description: "Show and update the user's unfinished project tasks and annual, monthly and weekly goals on their Pending dashboard. Use for /pending, \"what's pending\", \"my goals\", or done:/add:/drop:/doing:/goal: updates."
---

# Pending

Keeps track of every task the user started across their projects and hasn't finished. Examples: a strategy deck, a first newsletter issue, an outreach list. The **Pending dashboard** artifact is the master list. The user works in it directly: a kanban board (To do / Doing / Done), a list view grouped by project, a project filter, and add, edit, delete and drag. This skill keeps that list complete and lets the user update it from chat.

Use this skill whenever the user types /pending or asks "what's pending", "what haven't I finished", "my open tasks", "what am I behind on" or "what's left on the newsletter". Also use it when they say "done:", "doing:", "add:" or "drop:" about a task, or ask what to work on next across their projects.

## The dashboard (source of truth)

- Artifact slug: `{{ARTIFACT_SLUG}}`
- URL: {{ARTIFACT_URL}}
- Page source: `dashboard.html` in this folder. On first use, publish it as an artifact with a database that has the collections `tasks`, `goals` and `settings`, then put the slug and URL above.
- Data: database collection `tasks`, one document per task. Read it with `db_list` (collection `tasks`) and write it with `db_write`. These tools come from the claude-artifacts server, so load them with ToolSearch if they're deferred.

Task document fields:

| Field | Values |
|---|---|
| title | short task name |
| project | one of the names in the project list (below) |
| status | `todo` · `doing` · `done` |
| due | `YYYY-MM-DD`, or `""` if unknown (never invent one) |
| priority | `high` · `med` · `low` |
| next | one short next action that starts with a verb, or `""` |
| source | where it came from, e.g. `Chat "Newsletter plan", 2 Dec` |
| flag | optional: `Possibly done?` or `Still on?` |
| created | ISO timestamp |
| doneAt | ISO timestamp when done, else `""` |
| goalId | optional: id of the goal this task counts toward |

New document ids: `t` + a short random string. Every write to an existing document needs its `ifVersion` from `db_list`, so read before you write, and send one `db_write` call at a time.

**Project list:** document `settings/projects`, field `list`. It is the fixed, ordered set of projects the dashboard shows, even projects with no tasks yet. For example: {{PROJECT_1}}, {{PROJECT_2}}, {{PROJECT_3}}. Always read it first with `db_list` on `settings`.
- Every task's `project` must be one of those names, spelled exactly the same.
- Sort each new task into the closest project. For example, CVs and interviews go under "Job Search".
- Never create a new project on your own. If a task fits none of the projects, ask the user where it goes.
- When the user asks to add, rename or remove a project, update `list` (and rename the `project` field on its tasks). Ask before deleting a project that still has tasks.
- If the user has removed a project, don't add tasks for it again.

**Goals:** collection `goals`, one document per goal. The dashboard shows them in a Goals view with Annual, Monthly and Weekly columns.

| Field | Values |
|---|---|
| title | the goal, e.g. "Reach 1,000 Instagram followers" |
| period | `year` · `month` · `week` |
| project | a project-list name, or `""` for a personal goal |
| type | `number` (progress = current ÷ target) · `tasks` (progress = linked tasks done ÷ linked tasks) · `tick` (`done` true/false) |
| current, target, unit | for `number` goals, e.g. 320 / 1000 followers |
| due | optional `YYYY-MM-DD` deadline |
| done | for `tick` goals |
| created | ISO timestamp |

Goals are the user's own aims, so only add one when the user states it. Link a task to a goal by setting the task's `goalId`; each task can count toward one goal.

## Mode 1: `/pending` (show and refresh)

Run it straight away, because the user invoked a fixed routine.

1. **Read the dashboard.** Run `db_list` on `tasks`. That is the current state. Anything the user moved, edited or deleted there is final.
2. **Look for new tasks.**
   - Read the memory `/areas/*.md` files and `/topics/recent-work.md`. Look for work that has started but isn't finished: "building", "planned for", "working on", "drafting", goals with deadlines.
   - Search past chats with `conversation_search`, using active project names plus "next steps", "draft" and "to do". Then run `recent_chats` for the last 30 days, or since the newest `created` date in the data.
   - Chat summaries with **"Open items:"** or "has not yet answered/confirmed" are the strongest signals. Dated plans (roadmaps, `- [ ]` checklists) give you tasks with due dates.
   - A suggestion that only Claude made counts only if the user took it up.
   - Use about 5–8 searches.
3. **Merge carefully.**
   - Skip anything already on the dashboard under any status, including done.
   - A task missing from the dashboard may have been deleted by the user on purpose. If its source is older than the newest `created` date, leave it out.
   - Add only tasks that are new since the last run. Give them status `todo`.
   - If something looks finished, or is stale (45+ days old, or its event date has passed), set `flag` to `Possibly done?` or `Still on?`. Don't move it to done yourself.
4. **Write the new tasks** with `db_write`, using `set` on new ids.
5. **Reply briefly.** Read `goals` too. Give a short table of open, overdue and due-this-week counts by project. List the 3–5 most urgent tasks, overdue first. Name what you added. Add one line on goals: how many are reached, and any weekly goal still at 0. Then point to the dashboard link. Make a `pending-YYYY-MM-DD.md` snapshot only if the user asks for a file. If they name a project ("/pending newsletter"), cover only that project.

Use the user's time zone ({{TIME_ZONE}}) for "today" and for what counts as overdue.

## Mode 2: chat updates

These are explicit requests, so change the data in the same turn. Run `db_list` first to get the ids and versions.

- **done: X**: `update` with status `done`, `doneAt` now, and `flag` removed. Reply in one line, e.g. "Done: strategy deck. 11 open."
- **doing: X**: status `doing`.
- **add: X to Y** (optionally with a due date, priority or next step): `set` a new doc with status `todo` and source `Added from chat, <date>`. If Y isn't in the project list, ask whether to add it as a new project first.
- **drop: X**: `delete` with `ifVersion`.
- **goal: X** (e.g. "goal: 500 newsletter subscribers by June, annual"): `set` a new doc in `goals`. Infer the period and type from the user's words, and ask only if the period is unclear.
- **"+2 followers on the Instagram goal" / "goal done: X"**: `update` `current` or `done`.
- **"link the CV tasks to the job goal"**: set `goalId` on those tasks.
- **Edits like "move the deck to 20 Dec"**: `update` the field.
- If more than one task could match X, ask which one in a single short question.
- Put several updates in one `db_write` call.

## Notes

- Leave out recurring routines such as weekly tutoring lessons. They aren't tasks with an end.
- Never put health, finance or other sensitive details in a task.
- If the dashboard can't be reached (a tool error or a missing slug), say so. Fall back to a markdown checklist built the same way, and don't create a second dashboard.

# Productivity Skills for AI Agents

![Productivity Skills](assets/hero.png)

Seven skills that help you get more done with Claude. They track unfinished work, file your meeting notes, collect posts and transcripts, look after your GitHub, and plan AI teams and mobile apps.

Designed by [Anjalee Perera](https://www.linkedin.com/in/anjaleeperera/), an aspiring marketing engineer in Auckland, New Zealand. I design the workflow, the rules and the checks. Claude writes the code.

**Suggestions welcome!** Have a fix or an idea? [Open a pull request](#contributing).

Have a problem or a question? [Open an issue](https://github.com/anjaleeperera/productivity-skills/issues).

## What are Skills?

Skills are text files that teach an AI agent how to do one job: the steps, the rules and the checks. Add one to Claude, ask for the job in normal words, and it follows the skill.

## How Skills Work Together

Four skills look after places where work gets lost.

<pre align="center">
                 ┌──────────────────────────────┐                  
                 │      Your work and chats     │                  
                 └──────────────┬───────────────┘                  
      ┌────────────────┬────────┴───────┬────────────────┐         
      ▼                ▼                ▼                ▼         
┌───────────┐   ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  
│  pending  │   │ smart-notes │  │  context-   │  │   github-   │  
│           │   │             │  │  builder    │  │   manager   │  
├───────────┤   ├─────────────┤  ├─────────────┤  ├─────────────┤  
│ tasks and │   │ meeting     │  │ brand and   │  │ repos,      │  
│ goals     │   │ notes       │  │ project     │  │ READMEs,    │  
│           │   │             │  │ files       │  │ privacy     │  
└───────────┘   └─────────────┘  └─────────────┘  └─────────────┘  
</pre>

Three more help you start something new:

<pre align="center">
┌──────────────────────┐    ┌──────────────────────┐    ┌──────────────────────┐
│     cloud-reach      │    │  ai-team-architect   │    │  mobile-app-prompt-  │
│                      │    │                      │    │  builder             │
├──────────────────────┤    ├──────────────────────┤    ├──────────────────────┤
│ a link becomes       │    │ your goal becomes    │    │ an idea becomes      │
│ a clean note         │    │ a team of skills     │    │ a build brief        │
└──────────────────────┘    └──────────────────────┘    └──────────────────────┘
</pre>

Use any of them on its own. None depends on another.

## Available Skills

<table>
<tr>
<td width="50%" valign="top">
<a href="skills/pending/SKILL.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/pending-dark.png"><img src="assets/pending-light.png" alt="Pending" width="100%"></picture></a>
<p><a href="skills/pending/SKILL.md"><b>Pending</b></a><br>A dashboard of tasks and goals that Claude updates from chat. It also finds unfinished work in your past chats.</p>
</td>
<td width="50%" valign="top">
<a href="skills/smart-notes/SKILL.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/smart-notes-dark.png"><img src="assets/smart-notes-light.png" alt="Smart Notes" width="100%"></picture></a>
<p><a href="skills/smart-notes/SKILL.md"><b>Smart Notes</b></a><br>Saves new Granola meeting notes to one Google Doc, with a tab per note, then emails you a summary.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="skills/context-builder/SKILL.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/context-builder-dark.png"><img src="assets/context-builder-light.png" alt="Context Builder" width="100%"></picture></a>
<p><a href="skills/context-builder/SKILL.md"><b>Context Builder</b></a><br>Interviews you, then writes the brand and project files that AI should read before it drafts anything.</p>
</td>
<td width="50%" valign="top">
<a href="skills/github-manager/SKILL.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/github-manager-dark.png"><img src="assets/github-manager-light.png" alt="GitHub Manager" width="100%"></picture></a>
<p><a href="skills/github-manager/SKILL.md"><b>GitHub Manager</b></a><br>Publishes your skills, checks repos for problems and private details, and emails a weekly report.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="skills/cloud-reach/SKILL.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/cloud-reach-dark.png"><img src="assets/cloud-reach-light.png" alt="Cloud Reach" width="100%"></picture></a>
<p><a href="skills/cloud-reach/SKILL.md"><b>Cloud Reach</b></a><br>Reads public posts, videos and podcasts from a link, and picks the cheapest tool that works.</p>
</td>
<td width="50%" valign="top">
<a href="skills/ai-team-architect/SKILL.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ai-team-architect-dark.png"><img src="assets/ai-team-architect-light.png" alt="AI Team Architect" width="100%"></picture></a>
<p><a href="skills/ai-team-architect/SKILL.md"><b>AI Team Architect</b></a><br>Designs an AI team for your business, then writes a ready-to-use skill file for every role.</p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="skills/mobile-app-prompt-builder/SKILL.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/mobile-app-prompt-builder-dark.png"><img src="assets/mobile-app-prompt-builder-light.png" alt="Mobile App Prompt Builder" width="100%"></picture></a>
<p><a href="skills/mobile-app-prompt-builder/SKILL.md"><b>Mobile App Prompt Builder</b></a><br>Turns an app idea into a project brief and a prompt you can paste into Claude Code.</p>
</td>
</tr>
</table>

## Installation

### Option 1: Upload to the Claude App (No Coding)

1. Click the green **Code** button, choose **Download ZIP**, and unzip it.
2. Open the `skills` folder and pick a skill.
3. Replace every `{{PLACEHOLDER}}` in the skill's `SKILL.md` with your own details. [What You Need](#what-you-need) lists them.
4. Zip that one folder and upload it to Claude as a skill.

### Option 2: CLI Install

Use [npx skills](https://github.com/vercel-labs/skills) if you work in Claude Code or another coding agent:

```bash
# Install all skills
npx skills add anjaleeperera/productivity-skills

# Install specific skills
npx skills add anjaleeperera/productivity-skills --skill pending smart-notes

# List available skills
npx skills add anjaleeperera/productivity-skills --list
```

Then replace the `{{PLACEHOLDER}}` values in each skill you installed.

### Option 3: Clone and Copy

```bash
git clone https://github.com/anjaleeperera/productivity-skills.git
mkdir -p .claude/skills
cp -r productivity-skills/skills/* .claude/skills/
```

### Option 4: Fork and Customise

Fork this repo, change the skills to suit you, and install from your fork.

## What You Need

A Claude plan that supports skills, and these details for the skill you pick:

| Skill | Fill in | Connect |
|---|---|---|
| `pending` | The link to your dashboard, after publishing `dashboard.html` as a Claude artifact with a database | Nothing |
| `smart-notes` | Your email, an empty Google Doc | Granola, Composio with Google Docs, Gmail |
| `context-builder` | Nothing | Nothing |
| `github-manager` | Your GitHub username, no-reply email, and who your portfolio is for | GitHub, Gmail |
| `cloud-reach` | Nothing | At least one of Firecrawl, Composio with GetAnyAPI, or Apify (some cost money) |
| `ai-team-architect` | Nothing | Nothing |
| `mobile-app-prompt-builder` | Nothing | Nothing. Building the app needs Expo, Supabase and Vercel accounts |

`context-builder` is the easiest one to start with.

## Usage

Ask for the job in normal words:

```
"/pending"
→ Uses pending

"done: strategy deck"
→ Uses pending

"Save my new meeting notes"
→ Uses smart-notes

"Build context files for my brand"
→ Uses context-builder

"Check my GitHub"
→ Uses github-manager

"Get me the transcript of this video" (paste the link)
→ Uses cloud-reach

"Design a marketing team for my one-person business"
→ Uses ai-team-architect

"I have an app idea"
→ Uses mobile-app-prompt-builder
```

You can also call a skill directly, for example `/pending`.

## Skill Categories

### Plan
- `pending` - Task board, list view and goals, updated from chat

### Capture
- `smart-notes` - Granola notes filed in one Google Doc
- `context-builder` - Brand, project and brief files for better AI drafts
- `cloud-reach` - Posts, transcripts, comments and profiles from public links

### Maintain
- `github-manager` - Publishing, health checks and portfolio advice

### Build
- `ai-team-architect` - AI team plan plus a skill file per role
- `mobile-app-prompt-builder` - App brief and Claude Code prompt

## Design Choices

- **One master list.** The Pending dashboard is the source of truth. Anything you delete there stays deleted.
- **Notes are copied word for word.** Smart Notes checks the text after saving and never edits an existing note.
- **Gaps are marked, not guessed.** Context Builder writes MISSING instead of inventing an answer.
- **Cheapest route first.** Cloud Reach sets a cost limit on every paid call.
- **Public content only.** Cloud Reach never signs in or opens private accounts.
- **Ask before every change.** GitHub Manager shows you the change and waits for a yes.

## What Has Been Tested

The GitHub Manager health check was tested on two real repos. Its publishing steps are new. The routes marked ✅ in Cloud Reach were tested in November 2026.

My own versions run with my accounts and documents. In these public copies, private details are replaced with placeholders. Nobody has set up the public copies from scratch yet, so please open an issue if a step is unclear.

## More Skills

[Marketing skills](https://github.com/anjaleeperera/marketing-skills) · [Career skills](https://github.com/anjaleeperera/career-skills) · [Learning skills](https://github.com/anjaleeperera/learning-skills)

## Contributing

Pull requests and issues are welcome. Please leave out personal details, passwords and API keys.

## Credits

All seven are my own designs, with code written by Claude.

## License

[MIT](LICENSE).

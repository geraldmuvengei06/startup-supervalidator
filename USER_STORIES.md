# Startup Auditor — User Flows & Stories

---

## Who Uses This

**Primary persona: The Non-Technical Founder**
Sarah runs a design agency, has a SaaS idea she keeps thinking about, and has never shipped a side project because she always gets stuck at "how do I build this." She uses Notion daily. She can run a terminal command if someone tells her exactly what to type.

**Secondary persona: The Technical PM**
Marcus is a senior PM at a startup. He has 4 ideas in a Notion page right now. He can code but doesn't want to — he'd rather validate first. He's tried ChatGPT for idea feedback but feels like the responses are too generic and encouraging.

---

## Story Map Overview

```
DISCOVER          SETUP             AUDIT              DEPLOY            RETURN
─────────         ─────────         ─────────          ─────────         ─────────
Hears about  →   Installs &    →   Writes idea   →   Gets waitlist →   Re-audits
the tool         configures        gets audited       page live         new ideas
                 once
```

---

## US-01 · First-Time Setup

**As a** first-time user,
**I want to** configure the tool once and never think about credentials again,
**so that** every future run feels instant.

### Acceptance Criteria
- Running `npx startup-auditor` for the first time detects which credentials are missing
- The CLI tells me exactly what I need to do before asking me to do it — no surprises
- Notion OAuth opens in my browser automatically — I don't touch a config file for it
- GitHub auth shows a short code in my terminal and a URL to visit — no copying long tokens
- Vercel token is the only thing I paste manually (into `.env`)
- After completing setup, all tokens are saved — running the tool again skips all auth steps
- Running `startup-auditor --reset` clears everything so I can start fresh

### Terminal Experience
```
╔══════════════════════════════════════════╗
║        🚀 Startup Idea Auditor           ║
║   Validate your idea before you build    ║
╚══════════════════════════════════════════╝

◆ First-time setup detected.
  You'll need to authorize 2 services before we start:
  → Notion (browser will open)
  → GitHub (a code will appear here)
  Tokens are saved locally — you only do this once.

◆ Ready to authorize? › Yes

⠋ Connecting to Notion...
  [browser opens for Notion OAuth]
✓ Connected to Notion

◆ GitHub auth:
  Visit: https://github.com/login/device
  Code:  ABCD-1234
  Waiting for authorization...
✓ GitHub authorized
```

---

## US-02 · Settings Page Auto-Creation

**As a** first-time user,
**I want** the tool to set up my Notion workspace automatically,
**so that** I don't have to manually create any pages or databases in Notion.

### Acceptance Criteria
- On first run, the tool searches my Notion workspace for a page titled "Startup Auditor Settings"
- If not found, it creates the page automatically using MCP and tells me where it is
- The settings page contains an embedded "Idea Pages" database — already set up with the right columns
- I can open the settings page URL shown in the terminal to see what was created
- On every subsequent run, the settings page is found and used without re-creating it

### Terminal Experience
```
⠋ Checking Notion workspace...
✓ First run detected — setting up your workspace

◆ Created: Startup Auditor Settings
  notion.so/Startup-Auditor-Settings-abc123
  (Your ideas and waitlist data will all live here)
```

### What Gets Created in Notion
```
📄 Startup Auditor Settings
  └── 🗃️ Idea Pages [database]
        Columns: Idea Name | Status | Waitlist URL | Created | Last Audited
```

---

## US-03 · Writing a New Idea

**As a** founder with an idea in my head,
**I want** the tool to create a structured Notion page for me to fill in,
**so that** I know exactly what information to provide and don't miss anything important.

### Acceptance Criteria
- I'm shown a list of my existing ideas (if any) plus a "+ Create new idea" option
- Selecting "Create new" creates a blank idea page in Notion immediately
- The page opens in my browser automatically
- The page has clear section prompts — not blank, not overwhelming
- The terminal waits for me and only continues when I press Enter
- The new idea appears in my Idea Pages database with status "Draft"

### Terminal Experience
```
◆ Which idea do you want to audit?
  ○ Slack for async video reviews (Draft)
  ○ AI invoice parser for freelancers (Audited-Yellow)
  ● + Create new idea

⠋ Creating your idea page in Notion...
✓ Idea page created

◆ Your page is ready:
  notion.so/Untitled-Idea-xyz789
  Fill in the sections, then come back here.

◆ Press Enter when your idea is written ›
```

### What the Created Notion Page Looks Like
```
# Untitled Idea

## Problem
What specific painful problem does this solve? Who is suffering from it?

## Solution
What is your proposed solution?

## Target User
Who exactly is this for? Be specific (not "everyone").

## Market Size
How big is this opportunity? Rough TAM estimate.

## Competitors
What do people use today to solve this? Why isn't that good enough?

## Why Now
What has changed in the last 1-2 years to make this viable today?

## Revenue Model
How will this make money?
```

---

## US-04 · Auditing an Existing Idea

**As a** founder who already has an idea written in Notion,
**I want** to run the audit on it without re-typing anything,
**so that** I can iterate quickly on ideas I've already documented.

### Acceptance Criteria
- My existing ideas appear in the selection list with their current status visible
- I can pick any idea regardless of its current status (including re-auditing previous ones)
- The tool reads the idea content directly from Notion — I don't paste anything into the terminal
- The audit runs without me doing anything further after selection
- If the idea page is empty or only has template headers, I get a clear warning instead of a useless audit

### Terminal Experience
```
◆ Which idea do you want to audit?
  ● Slack for async video reviews (Draft)
  ○ AI invoice parser for freelancers (Audited-Yellow)
  ○ + Create new idea

⠋ Reading your idea from Notion...
✓ Idea loaded

⠋ Running AI audit — analysing 5 failure patterns...
✓ Audit complete
```

---

## US-05 · Receiving a Red Verdict

**As a** founder whose idea has serious problems,
**I want** to receive specific, honest feedback about what's wrong,
**so that** I know exactly what to fix before trying again — rather than wasting time building something that won't work.

### Acceptance Criteria
- The verdict is displayed clearly with a color-coded score
- Each failure pattern shows its individual score and reasoning — not just a summary
- The full audit report is written to my Notion idea page so I can refer back to it
- My idea's status in the database updates to "Audited-Red"
- The CLI exits cleanly with a constructive message — not an error state
- I'm told what to do next

### Terminal Experience
```
  🔴 NOT YET — Score: 3.2/10

  The core pain point is unclear — it's solving a problem
  that most target users have already worked around with
  existing tools. Distribution has no clear path.

◆ Full report written to your Notion page.
  Fix the flagged issues and run again.

  notion.so/Slack-for-async-video-reviews-abc123
```

### What Gets Written to Notion
```
────────────────────────────────────────
🔴 Startup Audit Report — 12 March 2026

[Callout] This idea has fundamental gaps in pain point clarity
and distribution strategy that need to be addressed before building.

📊 Overall Score
3.2 / 10 — Verdict: RED

🔍 Failure Pattern Analysis
❌ No Clear Pain Point — 2/10
   [detailed reasoning from Claude...]

✅ Market Too Small — 7/10
   [detailed reasoning...]

❌ No Distribution Moat — 3/10
   [detailed reasoning...]
...

⚡ Key Insights
• 🚨 Top Risk: No clear answer to "why would anyone switch"
• 💡 Top Opportunity: The async angle is genuinely underexplored
• 👉 Next Step: Interview 5 people who do async video reviews today
```

---

## US-06 · Receiving a Yellow Verdict

**As a** founder whose idea is promising but risky,
**I want** to make an informed decision about whether to proceed,
**so that** I'm not blindly pushed forward or blindly stopped.

### Acceptance Criteria
- The yellow verdict is shown with which specific patterns are flagging concerns
- I'm given the choice to proceed or stop — the tool does not decide for me
- If I choose to stop, I get a constructive message about what to address
- If I choose to proceed, the tool continues to page generation without re-running the audit
- My status updates to "Audited-Yellow" regardless of my choice

### Terminal Experience
```
  🟡 PROCEED WITH CAUTION — Score: 5.4/10

  Strong pain point and timing, but distribution is unclear
  and the market size estimate is optimistic. Worth validating
  with real users before investing further.

⚠ 2 patterns flagged concerns:
  · No Distribution Moat (4/10)
  · Market Too Small (4/10)

◆ Risks noted. Generate a waitlist page anyway? › Yes / No
```

---

## US-07 · Receiving a Green Verdict and Getting a Live Waitlist Page

**As a** founder whose idea passes the audit,
**I want** a live waitlist landing page deployed automatically,
**so that** I can start collecting real signal from real people within minutes — not weeks.

### Acceptance Criteria
- Green verdict proceeds to page generation automatically (no extra prompt needed)
- The generated landing page content is specific to my idea — not a generic template
- Every section (hero headline, problem statements, who it's for) reads like it was written for my product
- A GitHub repo is created in my account containing all the source code
- The page is live on Vercel on a public URL
- The live URL is written back to my Notion idea page as a callout block
- My idea's status updates to "Waitlist-Live" with the URL stored in the database
- Email signups from the landing page go into a Notion database I can see immediately

### Terminal Experience
```
  🟢 GREEN LIGHT — Score: 8.1/10

  Clear pain, strong timing, and a distribution path through
  existing developer communities. The solution complexity is
  well-matched to an MVP scope.

⠋ Generating your waitlist landing page...
✓ Landing page generated

⠋ Creating GitHub repo...
✓ github.com/sarahdesigns/async-review-tool

⠋ Creating waitlist database in Notion...
✓ Waitlist database ready

⠋ Deploying to Vercel...
✓ Deployed in 47 seconds

⠋ Saving to Notion...
✓ Live URL saved to your idea page

┌─────────────────────────────────────────┐
│  🎉 Done                                │
│                                         │
│  Your waitlist is live:                 │
│  https://async-review-tool.vercel.app   │
│                                         │
│  GitHub: github.com/you/async-review-tool│
│  Signups → saved to your Notion DB      │
└─────────────────────────────────────────┘

Share the link. Collect emails. Validate before you build.
```

### What the Waitlist Page Looks Like (Notion page after run)
```
[all original idea content]

────────────────────────────────────────
🟢 Startup Audit Report — 12 March 2026
[audit report blocks]

🚀 Waitlist live: https://async-review-tool.vercel.app
```

---

## US-08 · Collecting Waitlist Signups in Notion

**As a** founder with a live waitlist page,
**I want** every email signup to appear in my Notion workspace automatically,
**so that** I can see real validation data in the same place I manage everything else.

### Acceptance Criteria
- Every email submitted on the landing page appears as a new row in the Notion waitlist database
- Each row contains: email address, timestamp, and source ("waitlist-page")
- The database is nested inside my Startup Auditor Settings page — easy to find
- I can view, filter, and export signups directly from Notion
- If the Notion write fails (e.g. rate limit), the user sees a 500 error on the page — not a silent failure

### What the Notion Waitlist Database Looks Like
```
🗃️ Async Review Tool — Waitlist

Email                    | Signed Up           | Source
─────────────────────────┼─────────────────────┼──────────────
hello@janedoe.com        | March 12, 2026 9:14 | waitlist-page
marcus@pm.io             | March 12, 2026 9:31 | waitlist-page
founder@ycombinator.com  | March 12, 2026 11:02| waitlist-page
```

---

## US-09 · Re-Auditing an Idea After Improvements

**As a** founder who received a red or yellow verdict,
**I want** to re-run the audit after I've improved my idea,
**so that** I can track whether my thinking has genuinely improved or just shifted.

### Acceptance Criteria
- I can select any previously audited idea from the list and run it again
- The new audit report is appended to the same Notion page below the previous report (not replacing it)
- Each report has a clear date stamp so I can see the progression
- My status updates to reflect the new verdict
- If the new verdict is green and the previous was red/yellow, the tool acknowledges the improvement

### Terminal Experience
```
◆ Which idea do you want to audit?
  ● AI invoice parser for freelancers (Audited-Yellow — last run March 10)
  ○ Async video reviews (Waitlist-Live)
  ○ + Create new idea

◆ This idea was last audited 2 days ago with a Yellow verdict.
  Run a fresh audit? › Yes
```

---

## US-10 · Running the Tool Again (Returning User, No Auth Needed)

**As a** returning user,
**I want** the tool to just work when I run it again,
**so that** the friction of using it repeatedly is near zero.

### Acceptance Criteria
- All tokens are cached — no browser windows, no codes, no prompts about auth
- The Settings page is found immediately — no setup messages
- I go straight to the idea selection list
- Total time from running the command to seeing the audit verdict: under 60 seconds

### Terminal Experience
```
╔══════════════════════════════════════════╗
║        🚀 Startup Idea Auditor           ║
║   Validate your idea before you build    ║
╚══════════════════════════════════════════╝

✓ Connected to Notion

◆ Which idea do you want to audit?
  ○ Async video reviews (Waitlist-Live)
  ○ AI invoice parser for freelancers (Audited-Yellow)
  ● + Create new idea
```

---

## Edge Cases (What Should Happen, Not How)

| Situation | Expected Behaviour |
|---|---|
| User presses Enter before filling in idea page | Warn "Your idea page looks empty. Fill in at least the Problem and Solution sections, then press Enter." — do not proceed |
| Idea page only has template headers, no actual content | Same as above — detect by checking if any section has content beyond the placeholder text |
| GitHub repo name already exists in user's account | Append a short suffix (e.g. `-2`) to the slug and retry once. Inform the user. |
| Vercel deploy takes longer than 2.5 minutes | Stop polling, print the Vercel dashboard URL, tell the user to check manually. The code is already pushed to GitHub. |
| Notion write fails after deploy | Non-fatal. Print the live URL to terminal prominently regardless. Don't exit with an error. |
| User cancels mid-flow (Ctrl+C) | Exit cleanly. Any Notion pages already created remain — they're not rolled back. |
| User runs the tool with no internet | Auth checks fail fast with a clear "No connection" message rather than a cryptic timeout |
| Vercel project name already exists (different idea, same slug) | Append a random 4-char suffix. e.g. `my-idea-a3f9`. Inform the user of the actual deployed URL. |

---

## What Lives Where (The User's Mental Model)

After using the tool, a user should have a clear mental model of where everything is:

```
Notion Workspace
└── 📄 Startup Auditor Settings          ← the tool's home base
    ├── 🗃️ Idea Pages                    ← all ideas + their status
    ├── 🗃️ [Idea Name] — Waitlist        ← email signups per idea (created on deploy)
    └── 📄 [Each Idea Page]              ← full idea + audit report(s) + live URL
                                            (linked from Idea Pages database)

GitHub
└── [username]/[idea-slug]               ← Next.js waitlist page source code

Vercel
└── [idea-slug].vercel.app              ← live waitlist page
```

Everything flows back to Notion. That's the point.
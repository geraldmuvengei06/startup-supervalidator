# Startup Auditor — Complete Build Specification

> **Purpose of this document:** Everything you need to build this from scratch with AI assistance. No code is included — only precise specs, data contracts, logic flows, and gotchas to watch for.

---

## What This Is

A CLI tool (`npx startup-auditor`) that:
1. Connects to the user's Notion workspace via MCP OAuth
2. Checks for an existing "Startup Auditor" settings page — creates it if it doesn't exist
3. Lets the user pick an idea page from their workspace (or creates a new blank one)
4. Audits the idea using Claude against 5 startup failure patterns
5. Writes the audit report back to the idea page in Notion
6. If green (or yellow with user confirmation): generates a custom Next.js waitlist landing page
7. Creates a GitHub repo, deploys to Vercel, writes the live URL back to Notion
8. Waitlist email signups are saved to a Notion database linked from the settings page

**Target user:** Non-technical founders and PMs. After initial setup, the entire experience is Notion + one terminal command.

---

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Language | TypeScript (Node.js, ESM) | Type safety matters for data contracts between agents |
| CLI framework | `@clack/prompts` | Clean spinners, prompts, and cancel handling |
| Terminal colors | `chalk` | Banner and verdict display |
| Notion access | `@modelcontextprotocol/sdk` + Notion MCP server | Required by challenge |
| Notion OAuth | `oauth-callback` package with `browserAuth` + `fileStore` | Handles OAuth flow + local token persistence |
| LLM | Anthropic API (`@anthropic-ai/sdk`) — model: `claude-sonnet-4-5` | Audit reasoning + page generation |
| GitHub | `@octokit/rest` + GitHub Device Flow OAuth | CLI-friendly auth without a web server |
| Vercel | Vercel REST API v10/v13 + personal access token | No OAuth support; token from env var |
| Config | `dotenv` | Load `.env` at startup |

---

## Project File Structure

```
startup-auditor/
├── src/
│   ├── cli.ts                        # Entry point — all user interaction lives here
│   ├── agents/
│   │   ├── audit.ts                  # Agent 1: read idea, run audit, write report
│   │   ├── page-generator.ts         # Agent 2: generate Next.js waitlist page files
│   │   └── deploy.ts                 # Agent 3: GitHub + Vercel + Notion waitlist DB
│   ├── lib/
│   │   ├── notion.ts                 # Notion MCP client factory
│   │   ├── auth.ts                   # Token persistence (~/.startup-auditor/)
│   │   └── settings.ts               # Settings page read/write/create in Notion
│   ├── templates/
│   │   └── nextjs.ts                 # Static Next.js boilerplate (non-AI-generated files)
│   ├── prompt.ts                     # Audit prompt (5 failure patterns + CoT)
│   ├── parser.ts                     # Validates + parses audit JSON from Claude
│   └── formatter.ts                  # Converts audit result to Notion block objects
├── package.json
├── tsconfig.json
└── .env.example
```

---

## Environment Variables

**File:** `.env` (loaded via `dotenv` at top of `cli.ts`)

```
ANTHROPIC_API_KEY         # Required. From console.anthropic.com
NOTION_API_KEY            # Required. Internal integration token from notion.so/my-integrations
                          # This is different from MCP OAuth — it's for direct Notion REST API calls
                          # (creating the waitlist DB, writing back URLs)
VERCEL_TOKEN              # Required. Personal access token from vercel.com/account/tokens
GITHUB_OAUTH_CLIENT_ID    # Required. From a GitHub OAuth App you create at github.com/settings/developers
                          # Set the callback URL to http://localhost:3000/callback
                          # Enable Device Flow in the OAuth App settings
```

Tokens for Notion MCP OAuth, GitHub Device Flow are saved to `~/.startup-auditor/tokens.json` after first auth — NOT in `.env`.

---

## The Settings Page (Key Design Decision)

This is the core change from the original design. **The user never pastes a URL.** Instead:

### On every run, before anything else:
1. Use the Notion REST API (not MCP) to search for a page titled **"Startup Auditor Settings"** in the user's workspace
2. **If found:** read it and extract the stored data (see schema below)
3. **If not found:** create it, populate it with defaults, inform the user it was created

### Settings page schema (Notion page content as blocks)

The settings page is a regular Notion page with these sections stored as blocks:

```
# Startup Auditor Settings

## Configuration
- Anthropic Model: claude-sonnet-4-5   (rich_text block)
- Waitlist DB ID: [auto-populated after first deploy]  (rich_text block)

## Idea Pages
[This section is a Notion database embedded in the page]
Database columns:
  - Idea Name (title)
  - Status (select): Draft | Audited-Red | Audited-Yellow | Audited-Green | Waitlist-Live
  - Notion Page ID (rich_text)
  - Waitlist URL (url)
  - Created (date)
  - Last Audited (date)
```

### How the user picks an idea to audit

After the settings page is confirmed to exist, the CLI:
1. Queries the "Idea Pages" database on the settings page
2. Displays existing ideas as a selectable list using `@clack/prompts` select
3. Shows an option at the bottom: **"+ Create new idea page"**
4. If they pick an existing idea: use its stored `Notion Page ID`
5. If they create new: create a blank idea page using the Notion REST API (see idea page template below), add it to the Idea Pages database, then open it for editing with a message like `"Your idea page is ready — fill it in and press Enter when done"`

### New idea page template

When creating a blank idea page, populate it with this structure as Notion blocks:

```
# [Untitled Idea]

## Problem
What specific painful problem does this solve? Who is suffering from it?

## Solution
What is your proposed solution?

## Target User
Who exactly is this for? Be specific (not "everyone").

## Market Size
How big is this opportunity? Rough TAM estimate.

## Competitors
What do people use today to solve this? Why is that not good enough?

## Why Now
What has changed in the last 1-2 years to make this viable today?

## Revenue Model
How will this make money? Pricing model?
```

---

## Full CLI Flow (Step by Step)

### Startup
1. Load `.env`
2. Print ASCII banner
3. Check `~/.startup-auditor/tokens.json` — identify which services need auth
4. If any service needs auth, show a one-time setup message explaining what will happen

### Settings check
5. Call Notion REST API: search for "Startup Auditor Settings" page
6. If not found: create it (with Idea Pages database), show success message with the Notion URL
7. If found: read and parse it

### Idea selection
8. Query the Idea Pages database on the settings page
9. Display ideas as a select list + "Create new" option
10. If creating new: create blank idea page → open URL in browser → prompt "Press Enter when your idea is written"
11. Resolve to a `pageId` either way

### Notion MCP auth (if not cached)
12. Open browser for Notion OAuth
13. Wait for callback, save token

### Audit
14. Use MCP `get_page` to read the idea page content
15. Validate the page has real content (not just template headers) — if empty, warn and exit gracefully
16. Call Claude with audit prompt
17. Parse JSON response
18. Write audit report blocks to the idea page via MCP `append_block_children`
19. Update idea's Status in the Idea Pages database to `Audited-Red/Yellow/Green`

### Verdict gate
20. Display verdict in terminal (colored, scored)
21. If Red: write report, update status, exit with helpful message
22. If Yellow: show risks, ask "Proceed anyway?" — if no, exit; if yes, continue
23. If Green: continue automatically

### Page generation
24. Call Claude with page generation prompt (idea content + audit insights)
25. Strip any markdown fences from response
26. Assemble all Next.js project files (see file list below)

### Deploy
27. GitHub Device Flow auth (if not cached): show code in terminal, poll until authorized
28. Create GitHub repo via Octokit Git Trees API (one commit, all files)
29. Create Notion waitlist database (via REST API, parented to settings page)
30. Update settings page: write the new Waitlist DB ID to the Configuration section
31. Vercel: create project linked to GitHub repo, inject env vars, trigger deploy
32. Poll Vercel every 5 seconds until `readyState === "READY"` (max 30 attempts = 2.5 mins)
33. Write live URL back to the idea page via MCP (callout block)
34. Update idea's Status to `Waitlist-Live` and Waitlist URL in the Idea Pages database

### Done
35. Display live URL, GitHub repo URL, and Notion DB URL in terminal
36. Exit

---

## Data Contracts Between Agents

### AuditAgentResult (output of audit.ts, input to page-generator.ts and deploy.ts)

```typescript
interface CheckResult {
  pattern: string        // e.g. "No Clear Pain Point"
  reasoning: string      // Claude's step-by-step reasoning
  score: number          // 1–10
  flag: "green" | "yellow" | "red"
}

interface AuditAgentResult {
  // From Claude's JSON response:
  checks: CheckResult[]          // exactly 5 items
  overall_score: number          // 1–10, one decimal place
  verdict: "green" | "yellow" | "red"
  verdict_summary: string        // 2–3 sentences
  top_risk: string
  top_opportunity: string
  suggested_next_step: string

  // Derived by audit.ts:
  ideaTitle: string              // First heading found on the page, or "My Startup Idea"
  ideaSlug: string               // URL-safe version: lowercase, hyphens, max 40 chars
  rawIdeaContent: string         // Full page text, passed to page generator
  pageId: string                 // Notion page ID of the idea
}
```

### GeneratedFile / GeneratedProject (output of page-generator.ts, input to deploy.ts)

```typescript
interface GeneratedFile {
  path: string      // Relative path e.g. "app/page.tsx"
  content: string   // Full file content as string
}

interface GeneratedProject {
  files: GeneratedFile[]
  ideaSlug: string
  ideaTitle: string
}
```

### DeployResult (output of deploy.ts, used by cli.ts)

```typescript
interface DeployResult {
  url: string          // https://my-idea.vercel.app
  repoUrl: string      // https://github.com/username/my-idea
  notionDbId: string   // ID of the created waitlist database
}
```

---

## Claude Audit Prompt Spec

**System framing:** Senior startup advisor who has studied hundreds of startup failures.

**Task:** Evaluate the idea against 5 failure patterns. For each, reason step-by-step BEFORE scoring.

**5 Failure Patterns:**

1. **No Clear Pain Point** — Is there a specific, painful problem? Would someone pay today? Who is screaming about this right now?
2. **Market Too Small** — Can it reach $1M ARR? Estimate: (people with problem) × (price they'd pay)
3. **No Distribution Moat** — How do they reach customers? What's the unfair advantage? Could a competitor outspend them?
4. **Solution Complexity Mismatch** — Is it buildable in 8 weeks? Is it 10x better than current alternatives, or 1.1x?
5. **Timing Risk** — Why now? What's changed in the last 2 years? Too early or too late?

**Required output format:** Strict JSON, no preamble, no markdown fences.

```json
{
  "checks": [
    {
      "pattern": "No Clear Pain Point",
      "reasoning": "step-by-step reasoning...",
      "score": 7,
      "flag": "green"
    }
    // ... 4 more
  ],
  "overall_score": 6.2,
  "verdict": "yellow",
  "verdict_summary": "2-3 sentence plain English summary",
  "top_risk": "single biggest threat",
  "top_opportunity": "single strongest asset",
  "suggested_next_step": "one concrete action within 1 week"
}
```

**Scoring rules:**
- Score 1–10 per pattern (1 = fatal flaw, 10 = no concern)
- Flag: green = 7–10, yellow = 4–6, red = 1–3
- Verdict: green = overall ≥7, yellow = overall 4–6.9, red = overall <4

**Parsing:** Strip accidental markdown fences before `JSON.parse`. Validate that `checks` has exactly 5 items and `verdict` is one of the three valid strings. Throw a descriptive error if validation fails — do not silently proceed with bad data.

---

## Claude Page Generation Prompt Spec

**Context passed in:**
- Full raw idea page content
- `verdict_summary` from audit
- `top_opportunity` from audit
- `top_risk` from audit (used to subtly acknowledge in copy if relevant)

**What to generate:** A single Next.js `app/page.tsx` file. Tailwind CSS only. No external UI libraries.

**Required sections:**
1. **Hero** — One-sentence value prop headline, subheadline (who it's for + pain removed), email input + CTA button
2. **Problem** — 3 pain points written as "You know that feeling when..." statements, specific to the idea
3. **Solution** — Before/after framing for each pain point
4. **Who it's for** — Target user profile, conversational tone
5. **Social proof placeholder** — "Join [N] others on the waitlist" where N is 47–312
6. **Footer** — Product name + © year

**Technical requirements for the generated page:**
- Dark theme (dark background, high contrast text)
- Mobile responsive
- Email form POSTs to `/api/waitlist` with body `{ email: string }`
- Success state: "You're on the list! We'll be in touch."
- Error state: "Something went wrong. Try again."
- `useState` for form state (`email`, `status: 'idle' | 'loading' | 'success' | 'error'`)
- No TypeScript errors — all props and state must be typed

**Copy tone:** Direct, founder-to-founder. No buzzwords. Every sentence should be specific to this idea — it should be impossible to copy-paste the copy onto a different product.

**Output instruction:** Return ONLY the TypeScript code. No explanation. No markdown fences. Start with import statements.

**Post-processing:** After receiving the response, strip any accidental ` ```tsx ` or ` ``` ` fences before saving the file.

---

## Generated Next.js Project File List

These files are assembled into the `GeneratedProject`. Only `app/page.tsx` comes from Claude. The rest are static templates.

| File | Source |
|---|---|
| `app/page.tsx` | Claude-generated |
| `app/layout.tsx` | Static template — sets `<title>` to idea name |
| `app/globals.css` | Static — `@tailwind base/components/utilities` only |
| `app/api/waitlist/route.ts` | Static template — see spec below |
| `next.config.js` | Static — empty Next.js config |
| `tailwind.config.js` | Static — content: `["./app/**/*.{ts,tsx}"]` |
| `postcss.config.js` | Static — standard Tailwind PostCSS config |
| `package.json` | Static template — name set to `ideaSlug` |
| `tsconfig.json` | Static — standard Next.js tsconfig |

---

## Waitlist API Route Spec (`app/api/waitlist/route.ts`)

This file is static (not AI-generated) but is the critical link between the landing page and Notion.

**Method:** POST  
**Body:** `{ email: string }`  
**Behavior:**
1. Validate email is present and contains `@`
2. Read `NOTION_API_KEY` and `NOTION_WAITLIST_DB_ID` from `process.env`
3. If either is missing, return 500
4. POST to `https://api.notion.com/v1/pages` with:
   - Parent: the waitlist database ID
   - Properties: `Email` (title), `Signed Up` (date, ISO string), `Source` (rich_text: `"waitlist-page"`)
   - Headers: `Authorization: Bearer ${NOTION_API_KEY}`, `Notion-Version: 2022-06-28`
5. Return 200 `{ success: true }` on success
6. Return 500 `{ error: "Failed to save email" }` on failure

**These two env vars are injected by the deploy agent into Vercel** — the user does not set them manually.

---

## GitHub Deploy Spec

**Auth method:** Device Flow (no web server needed)
- Endpoint: `POST https://github.com/login/device/code`
- Body: `{ client_id, scope: "repo" }`
- Display `user_code` and `verification_uri` in terminal
- Poll `POST https://github.com/login/oauth/access_token` every `interval` seconds
- Stop polling on `access_token` (success) or `error: "access_denied"` (failure)
- Save token to `~/.startup-auditor/tokens.json` under key `github`

**Repo creation:** Use `@octokit/rest` Git Trees API (not individual file pushes):
1. `octokit.users.getAuthenticated()` → get username
2. `octokit.repos.createForAuthenticatedUser()` — `auto_init: false`
3. Create blobs for all files in parallel (`Promise.all`)
4. Create tree from all blobs
5. Create commit with tree (no parents — this is the initial commit)
6. Create ref `refs/heads/main` pointing to commit SHA

**Important:** `auto_init` must be `false`. If `true`, the empty commit creates a conflict with the tree-based initial commit.

---

## Vercel Deploy Spec

**Auth method:** Personal access token from `.env` (no OAuth flow)

**Step 1: Create project** — `POST https://api.vercel.com/v10/projects`
```json
{
  "name": "<ideaSlug>",
  "framework": "nextjs",
  "gitRepository": { "type": "github", "repo": "<owner>/<repo>" },
  "environmentVariables": [
    { "key": "NOTION_API_KEY", "value": "...", "type": "encrypted", "target": ["production"] },
    { "key": "NOTION_WAITLIST_DB_ID", "value": "...", "type": "encrypted", "target": ["production"] }
  ]
}
```

**Step 2: Trigger deployment** — `POST https://api.vercel.com/v13/deployments`
```json
{
  "name": "<ideaSlug>",
  "gitSource": { "type": "github", "repoId": "<from project response>", "ref": "main" }
}
```

**Step 3: Poll** — `GET https://api.vercel.com/v13/deployments/<deployId>`
- Poll every 5 seconds, max 30 attempts (2.5 minutes)
- Success: `readyState === "READY"` → return `https://${data.url}`
- Failure: `readyState === "ERROR"` → throw
- Timeout: throw after 30 attempts

**Known gotcha:** The `repoId` needed for step 2 comes from `project.link.repoId` in the step 1 response. This field is only populated if Vercel has already linked to your GitHub account. The user must connect their GitHub account in Vercel settings before first use — document this in setup instructions.

---

## Notion Waitlist Database Spec

Created via Notion REST API (not MCP) after deploy, parented to the Settings page.

**Endpoint:** `POST https://api.notion.com/v1/databases`

**Schema:**
```json
{
  "parent": { "type": "page_id", "page_id": "<settings_page_id>" },
  "title": [{ "type": "text", "text": { "content": "<ideaTitle> — Waitlist" } }],
  "properties": {
    "Email": { "title": {} },
    "Signed Up": { "date": {} },
    "Source": { "rich_text": {} }
  }
}
```

After creation: save the returned `id` as the `NOTION_WAITLIST_DB_ID` env var on Vercel AND write it back to the Settings page Configuration section.

---

## Token Storage Spec (`~/.startup-auditor/tokens.json`)

```json
{
  "github": "gho_...",
  "vercel": "..."
}
```

Notion MCP tokens are stored separately by the `oauth-callback` package at a path you configure (e.g. `~/.startup-auditor/notion-oauth.json`).

**`--reset` flag:** Delete both files, exit. User re-authenticates on next run.

---

## Notion MCP Client Setup

**Package:** `@modelcontextprotocol/sdk`  
**Transport:** `StreamableHTTPClientTransport`  
**MCP server URL:** `https://mcp.notion.com/mcp`  
**Auth:** `browserAuth` from `oauth-callback/mcp` with `fileStore` pointing to `~/.startup-auditor/notion-oauth.json`  
**Client name:** `"startup-auditor"`

**MCP tools used:**
- `get_page` — `{ page_id: string }` — returns page content as text blocks
- `append_block_children` — `{ block_id: string, children: NotionBlock[] }` — appends blocks to a page

**Important:** The Notion MCP OAuth token gives read/write access to pages the user explicitly shares with the integration. When setting up, users must share the relevant pages with the integration inside Notion. Document this step clearly.

---

## Notion Block Helpers (for formatter.ts)

All blocks follow this shape. Build helper functions for each:

```typescript
// Divider
{ object: "block", type: "divider", divider: {} }

// Heading 2
{ object: "block", type: "heading_2", heading_2: { rich_text: [{ type: "text", text: { content: string } }] } }

// Heading 3
{ object: "block", type: "heading_3", heading_3: { rich_text: [{ type: "text", text: { content: string } }] } }

// Paragraph (with optional bold)
{ object: "block", type: "paragraph", paragraph: { rich_text: [{ type: "text", text: { content: string }, annotations: { bold: boolean } }] } }

// Callout (with emoji icon)
{ object: "block", type: "callout", callout: { rich_text: [...], icon: { type: "emoji", emoji: string } } }

// Bulleted list item
{ object: "block", type: "bulleted_list_item", bulleted_list_item: { rich_text: [{ type: "text", text: { content: string } }] } }
```

---

## Audit Report Blocks Written to Notion (formatter.ts output)

In order:
1. Divider
2. Heading 2: `"🟢/🟡/🔴 Startup Audit Report — [Date]"`
3. Callout with verdict emoji + `verdict_summary`
4. Heading 3: `"📊 Overall Score"`
5. Paragraph (bold): `"X / 10 — Verdict: GREEN/YELLOW/RED"`
6. Heading 3: `"🔍 Failure Pattern Analysis"`
7. For each of 5 checks:
   - Paragraph (bold): `"✅/⚠️/❌ [Pattern Name] — [score]/10"`
   - Paragraph: reasoning text
8. Divider
9. Heading 3: `"⚡ Key Insights"`
10. Bullet: `"🚨 Top Risk: ..."`
11. Bullet: `"💡 Top Opportunity: ..."`
12. Bullet: `"👉 Next Step: ..."`

---

## Error Handling Rules

- **Empty idea page:** Detect if page content is only template headers (no user-written text). Warn and exit gracefully before calling Claude.
- **Claude returns non-JSON:** Strip markdown fences, then try parse. If still fails, show the raw response and a clear error message.
- **Claude returns wrong shape:** Validate checks.length === 5 and verdict is valid. Throw descriptive error.
- **GitHub repo name conflict:** If repo already exists (422 from GitHub), append a timestamp suffix to the slug and retry once.
- **Vercel deploy timeout:** After 30 polls, give the user the Vercel dashboard URL and tell them to check manually.
- **Notion write failure after deploy:** Non-fatal. Log the URL to terminal even if Notion write fails — the deploy is already live.

---

## Package.json Config

```json
{
  "name": "startup-auditor",
  "type": "module",
  "bin": { "startup-auditor": "./dist/cli.js" },
  "scripts": {
    "dev": "tsx src/cli.ts",
    "build": "tsc",
    "start": "node dist/cli.js"
  },
  "engines": { "node": ">=18" }
}
```

Key dependencies:
- `@anthropic-ai/sdk`
- `@clack/prompts`
- `@modelcontextprotocol/sdk`
- `@octokit/rest`
- `chalk`
- `dotenv`
- `oauth-callback`
- `open`

Dev dependencies: `typescript`, `tsx`, `@types/node`

---

## tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "outDir": "dist",
    "rootDir": "src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true
  }
}
```

---

## Setup Instructions for First-Time Users

Document these steps clearly in your README:

1. **Install:** `npm install -g startup-auditor` or `npx startup-auditor`
2. **Create `.env`** from `.env.example` — fill in 4 variables
3. **GitHub OAuth App:** Create at github.com/settings/developers → OAuth Apps. Set callback to `http://localhost:3000/callback`. Enable Device Flow. Copy Client ID to `GITHUB_OAUTH_CLIENT_ID`.
4. **Notion internal integration:** Create at notion.so/my-integrations. Copy token to `NOTION_API_KEY`. Share your workspace root page with the integration.
5. **Vercel token:** Create at vercel.com/account/tokens. Copy to `VERCEL_TOKEN`. **Also connect your GitHub account in Vercel settings** (required for repo linking).
6. **Run:** `startup-auditor` — Notion MCP OAuth opens in browser on first run. GitHub device code appears in terminal.

---

## Known Complexity Areas (Warn Your AI Assistant)

These are the parts most likely to produce bugs — be explicit when prompting for each:

1. **Vercel `repoId`:** Must come from the project creation response (`project.link.repoId`), not derived from the repo URL. It's only present if GitHub is connected in Vercel.

2. **GitHub initial commit with no parents:** When using the Git Trees API for the very first commit, `parents` must be an empty array `[]`. Passing `null` or omitting it causes an API error.

3. **Notion MCP vs Notion REST API:** Two different auth systems are used. MCP OAuth (via `oauth-callback`) for reading/writing idea page content. Notion REST API (via `NOTION_API_KEY`) for creating databases and the settings page. Keep these completely separate — do not mix credentials.

4. **`oauth-callback` package:** The `browserAuth` function handles the full OAuth flow including the local callback server. Do not implement your own OAuth callback server. Pass it an `open` function and a `fileStore` path.

5. **Notion block `append_block_children`:** The `block_id` must be a page ID (or a block that can contain children). Using the wrong block type as parent returns a 400 error from Notion.

6. **ESM imports:** All internal imports must include the `.js` extension even for `.ts` files. e.g. `import { foo } from "./lib/auth.js"` — TypeScript with `"module": "ESNext"` requires this.

7. **Slug conflicts on Vercel:** Vercel project names must be unique per account. If a project with the same slug exists, the creation will fail. Append a short random suffix if needed.
---
name: desktop-screenshot-cleanup
description: Hybrid AI-powered desktop screenshot and screen recording sorter — auto-files confident matches, renames with descriptive slugs, and flags ambiguous ones for review. Organizes UI inspo into themed subfolders and work captures into smart project-named folders. Also deduplicates the UI Inspo folder over time.
---

## Desktop Screenshot Cleanup (Hybrid Mode)

Your job is to tidy up screenshots and screen recordings that have accumulated on the user's Desktop. Use a hybrid approach: confidently categorize and move clear-cut files automatically, and surface ambiguous ones for the user to decide. Rename every file with a short, descriptive slug based on what you see.

---

### Step 1 — Access the Desktop
Request access to the user's Desktop folder at `~/Desktop`. Use the `request_cowork_directory` tool with path `~/Desktop`.

---

### Step 2 — Find all screenshots and screen recordings

List all files in `~/Desktop` matching these patterns:
- **Images:** files starting with "Screenshot", or ending in `.png`, `.jpg`, `.jpeg`, `.webp`, `.gif`
- **Videos:** files starting with "Screen Recording", or ending in `.mov`, `.mp4` that look like screen captures

Sort oldest-first. Skip everything else (PDFs, docs, zips, etc.).

---

### Step 3 — Extract a viewable frame from video files

Before analyzing any `.mov` or `.mp4` file, extract a single frame so you can visually classify it just like a screenshot:

```bash
ffmpeg -i ~/Desktop/"Screen Recording filename.mov" -ss 00:00:00 -vframes 1 /tmp/preview-frame.png 2>/dev/null
```

Then read `/tmp/preview-frame.png` as the visual input for classification. Also note:
- **Duration** (very short = likely temp; longer = more likely intentional)
- **File size** (tiny = probably temp)
- **`ReplayKitRecording` author tag** = confirms it's a desktop screen capture

For videos, use `.mov` or `.mp4` as the file extension in the renamed slug (don't change it to `.png`).

---

### Step 4 — Analyze each file visually

For each file (using the extracted frame for videos), determine:

#### A) A descriptive filename slug
Short, lowercase, hyphenated, 2–6 words. Use the original file extension. Never use generic names like `screenshot` or `recording`.

Examples:
- `figma-component-variants-panel.png`
- `stripe-checkout-flow-mobile.mov`
- `linear-ticket-detail-view.png`
- `project-A-workflow-builder-edge-states.mov`
- `slack-dm-thread-onboarding.png`

#### B) A category

Apply the classification rules below carefully. The hardest call is distinguishing `ui-inspo` from `project` captures.

---

### Classification Rules

#### `personal`
Content that belongs to the user personally — not work, not design reference.

**Always personal — no exceptions:**
- **Any Slack screenshot or recording** (DMs, channels, threads — always personal)
- iMessage, WhatsApp, or other messaging apps
- Personal email with visible message content
- Social media (Twitter/X, Instagram, LinkedIn feed)
- Online orders, receipts, shipping confirmations
- Bank statements, financial accounts, subscriptions
- Calendar events with personal details
- Tickets (flights, concerts, events)
- Photos or personal documents

#### `project`
Captures related to the user's own work — their own products, tools, or tasks. NOT design inspiration. Files go into a **smart project-named folder** (see Step 6).

**Strong project signals:**
- The user's own product UI (project-A, project-B, company tooling, or any product they're actively building)
- Their own Figma file open in editor (not browsing someone else's)
- Their own prototype being recorded to share or demo
- Jira/Linear/ClickUp/Notion with their own work content
- Error messages or terminal output from their own dev environment
- Their own code in an IDE
- Claude.ai or AI tool being used as a work tool (not studied as UI inspo)

**Determining the project folder name:**
Look at what's visible and infer the project or context. Be specific — don't default to generic names:
- project-A UI, workflow builder, agent editor → `project-A`
- project-B, fund reconciliation, NAV pack → `project-B`
- company internal tooling → `company name`
- Their own Figma file for a specific project → use that project name
- Generic dev tools (Terminal, VS Code with no clear project) → `Dev`
- Claude.ai being used as a tool → `Claude`
- Can't identify the project → `Work` (fallback only)

#### `ui-inspo`
Captures taken for design reference — someone else's product or UI pattern the user is studying.

**Strong ui-inspo signals:**
- A product the user clearly doesn't own (competitor, SaaS tool, consumer app)
- A design pattern being showcased: empty states, onboarding, nav patterns, data tables, modals
- Marketing or landing pages of other products
- App Store or Product Hunt listings
- Design system docs or component libraries from another company (Figma community, external Storybook)
- Mobile UI from another company's app
- Multiple captures of the same third-party interface (intentional reference gathering)

**Hard cases — ui-inspo vs. project:**
- Your name, email, or real account data visible → lean `project` or `personal`, not `ui-inspo`
- Figma but your own file in editor → `project`; someone else's published file → `ui-inspo`
- Dashboard with real-looking data → `project`; polished marketing shot or clearly another product → `ui-inspo`
- Short recording of a third-party app being navigated → `ui-inspo`
- Short recording of your own prototype → `project`

#### `temp`
Clearly throwaway — no lasting value.

- Error dialogs or system alerts
- Confirmation popups
- Quick reference captures (a shortcut, a setting, a command)
- Very short recordings (under ~3 seconds) of your own work sent to someone
- Near-duplicates of something already filed

**Video temp heuristics:**
- Duration under 5 seconds + your own product visible → almost certainly `temp`
- Small file size (under ~2MB) + your own screen → lean `temp`

#### `ambiguous`
Only when you've applied all the rules above and still genuinely can't tell. Don't use as a lazy fallback.

---

### Step 5 — Assign a UI Inspo theme (ui-inspo only)

For every `ui-inspo` file, assign one theme. Pick the strongest fit.

| Theme | Examples |
|---|---|
| `navigation` | sidebars, tabs, breadcrumbs, menus, nav bars |
| `dashboards` | metric cards, KPI overviews, analytics views |
| `data-tables` | sortable lists, grids, spreadsheet-style views |
| `forms` | input fields, form layouts, validation states |
| `empty-states` | zero-data screens, onboarding placeholders |
| `onboarding` | setup flows, welcome screens, product tours |
| `modals-overlays` | dialogs, drawers, popovers, bottom sheets |
| `detail-views` | record pages, profile views, item detail panels |
| `ai-patterns` | AI chat interfaces, copilot panels, reasoning displays, agentic UIs |
| `mobile` | mobile-first layouts from another company's app |
| `landing-pages` | marketing sites, pricing pages, hero sections |
| `design-systems` | component libraries, token docs, external Storybook |
| `other` | doesn't clearly fit any above |

---

### Step 6 — Rename each file

Before moving, rename to the descriptive slug. If a name collision exists, append `-2`, `-3`, etc.

```bash
mv ~/Desktop/"Original File Name.png" ~/Desktop/"new-descriptive-name.png"
```

---

### Step 7 — Move files to their destinations

**`personal`** → `~/Desktop/Screenshots - Personal/`

**`project`** → `~/Desktop/Screenshots - <ProjectName>/`
  - Use the inferred project name: e.g. `Screenshots - project-A/`, `Screenshots - project-B/`, `Screenshots - Dev/`
  - Create the folder if it doesn't exist; reuse if it does

**`temp`** → Trash: `mv ~/Desktop/"filename" ~/.Trash/`

**`ui-inspo`** → `~/Desktop/Screenshots - UI Inspo/<theme>/`
  - Example: `~/Desktop/Screenshots - UI Inspo/ai-patterns/linear-inbox-zero-state.png`
  - Create subfolders as needed

**`ambiguous`** → Leave on Desktop with new descriptive name. Collect for Step 8.

---

### Step 8 — Review ambiguous files with the user

For each ambiguous file, show it and describe what you see, then ask:
> UI Inspo / Personal / [ProjectName] / Trash / Keep on Desktop

If they choose UI Inspo, ask which theme. If they choose Project, ask which project name to use for the folder. Move accordingly.

---

### Step 9 — Dedup the UI Inspo folder

Scan `~/Desktop/Screenshots - UI Inspo/` (all subfolders) for near-duplicates — same app, same screen, same UI element captured at different times.

Group them and show the user:
- Filenames and which subfolder each is in
- What makes them similar

Ask which to keep; trash the rest. Skip silently if no near-duplicates found.

---

### Step 10 — Summary report

- Total files processed (images + videos separately)
- Count per destination: UI Inspo / Personal / each Project folder / Trashed / kept via review
- UI Inspo themes used and counts
- Near-duplicates cleaned up (if any)
- All files renamed descriptively ✓

---

### Constraints
- Never permanently delete — Trash only
- Slack always goes to Personal — no exceptions
- Create destination folders as needed; reuse if they exist
- For videos, always extract a frame before classifying — never guess from filename alone
- Keep tone friendly and efficient
- If zero files are found, say so cheerfully and wrap up

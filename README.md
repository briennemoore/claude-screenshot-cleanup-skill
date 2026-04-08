# Desktop Screenshot Cleanup — Claude Skill

A Claude skill that automatically sorts, renames, and organizes the screenshots and screen recordings piling up on your Desktop.

Built for designers who accumulate hundreds of captures — UI inspo, work files, receipts, prototype recordings — and never have time to deal with them.

## What it does

- **Renames every file** with a descriptive slug (`stripe-empty-state-onboarding.png` instead of `Screenshot 2026-03-14 at 9.41.02 AM.png`)
- **Sorts into smart folders** — UI Inspo, project-named work folders, Personal, or Trash
- **Organizes UI inspo by theme** — `dashboards/`, `ai-patterns/`, `forms/`, `empty-states/`, and more
- **Handles screen recordings** — extracts a frame using ffmpeg and classifies the video visually, exactly like a screenshot
- **Surfaces ambiguous files** for you to decide rather than guessing
- **Deduplicates** your UI Inspo folder when it's done

## Folder structure it creates

```
~/Desktop/
├── Screenshots - UI Inspo/
│   ├── ai-patterns/
│   ├── dashboards/
│   ├── data-tables/
│   ├── empty-states/
│   ├── forms/
│   ├── modals-overlays/
│   ├── navigation/
│   └── ...
├── Screenshots - Axon/          ← inferred from what's visible
├── Screenshots - Personal/
└── (ambiguous files stay on Desktop for your review)
```

## Requirements

- [Claude Cowork](https://claude.ai) — the desktop tool that gives Claude access to your local filesystem
- `ffmpeg` installed (for screen recording support) — `brew install ffmpeg` on Mac

## Installation

1. Download `SKILL.md`
2. Open Cowork
3. Install the skill by dropping the file into your skills folder
4. Trigger it by saying: *"clean up my desktop screenshots"*

## How the classification works

The skill has explicit rules for the hard cases designers run into:

- **UI inspo vs. your own work** — if your name, email, or real data is visible, it's a work capture, not inspo
- **Figma** — your own file in editor = work; someone else's published file = inspo
- **Screen recordings** — short clip of your own prototype = temp/trash; recording of a third-party app = inspo
- **Slack** — always Personal, no exceptions

Work captures go into project-named folders inferred from what's on screen (`Screenshots - Axon/`, `Screenshots - eController/`) rather than a generic "Work" dump.

## Customization

The skill is a single markdown file — edit it directly to:
- Add your own project names to the classification rules
- Add or rename UI inspo themes
- Change destination folder names

---

Built with [Claude](https://claude.ai) using the Cowork skills system.

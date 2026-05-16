# shipnotes

**Make your design work visible.** Every weekday at 9am, shipnotes turns your Figma edits, GitHub commits, and meeting calendar into a clean standup post in Slack — automatically. Free to run. 15-minute setup.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/flow-dark.svg">
    <img alt="shipnotes — how it works" src="docs/flow-light.svg" width="760">
  </picture>
</p>

## Why this matters

Engineers have commits. PMs have tickets. Designers have Figma frames buried across 17 files.

**The result: invisible work.** Your stakeholders don't see what shipped. Your manager can't quantify your impact at quarter-end. Performance reviews catch you scrambling to remember what you did three months ago. Your peers in eng have a green contribution graph; you have a folder named "explorations."

This isn't a confidence problem. It's a **visibility problem** — the design industry's open secret for a decade.

## What shipnotes does

Once a day, it pulls everything you actually did and posts a clean standup to Slack:

- **Yesterday's GitHub activity** — commits and PRs you authored
- **Yesterday's Figma activity** — files you edited, grouped by project
- **Yesterday's meetings** — duration, attendees, who organized
- **Composed by AI** — written in PM-style language ("Yesterday / Today / Blockers"), not "edited frame_3.png"

Posted to Slack at 9am sharp. Archived as JSON in the repo so your future self can search "when did I redesign the checkout?" and actually find the answer.

## What it doesn't do

This isn't a productivity tracker or a manager-surveillance tool. It posts what you already did, in language you already use, to a channel you control. Every signal is opt-in via env var — disable Figma if you don't want it, drop Calendar if your meetings are sensitive.

## Cost: $0 forever

| Layer | Service | Free tier? |
|---|---|---|
| Runtime | GitHub Actions cron | Unlimited on public repos |
| LLM | Gemini 2.5 Flash | 1500 req/day — you use ~1 |
| Delivery | Slack Incoming Webhook | Yes |
| Sources | Gmail, GitHub, Figma, Calendar APIs | All within free limits at this volume |

No VM. No Docker. No domain. No paid LLM. Everything runs on GitHub's runners.

If you'd rather use Claude (slightly nicer prose), set `ANTHROPIC_API_KEY` and the bot will prefer it — costs ~$0.001/run on Haiku 4.5.

## How it works

The diagram above is the whole story. In words:

1. **Cron** wakes the workflow on weekday mornings
2. **Pull** runs three sources in parallel: GitHub (commits + PRs), Figma (recently-edited files in your teams), Calendar (yesterday's events)
3. **Compose** sends the deduplicated activity to an LLM with a fixed prompt: PM-style standup, Slack mrkdwn, under 180 words
4. **Deliver** posts to your Slack via Incoming Webhook
5. *(Optional)* **Archive** writes the run as JSON in the repo — useful for a portfolio integration that reads from the latest

## Setup

See [docs/setup.md](docs/setup.md). One-time, ~15 minutes:

1. Fork this repo
2. Create your own API keys (Gemini, GitHub PAT, Slack webhook; optionally Figma + Google Calendar)
3. Paste each as a GitHub Secret
4. Enable Actions

The repo never contains your keys — they live as encrypted GitHub Secrets, decoded only inside the workflow run.

## License

MIT. Fork, modify, ship.

---

Built by [@eziohunter6](https://github.com/eziohunter6) for designers tired of being the invisible ones in the room.

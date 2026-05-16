# Setup

One-time, ~15 minutes. After this, shipnotes runs Mon–Fri at 9am in your timezone and posts to Slack. You don't touch it again.

## 1. Fork the repo

Click **Fork** on GitHub, clone locally:

```bash
git clone https://github.com/<your-username>/shipnotes.git
cd shipnotes
```

## 2. Required: get a Gemini API key (free, no card)

1. Open `https://aistudio.google.com/apikey`
2. Sign in with any Google account
3. **Create API key** → choose new or existing project → copy
4. The key looks like `AIza...` — keep it for step 7

## 3. Required: create a GitHub Personal Access Token

This lets the bot read your commits and PRs.

1. Open `https://github.com/settings/tokens/new?scopes=repo,read:user,read:org&description=shipnotes`
2. The right scopes are pre-checked — set **Expiration** to "No expiration" (or 1 year)
3. **Generate token** → copy (starts with `ghp_...`)

> **Commit-attribution gotcha:** GitHub's contributions API only counts commits whose author email is verified on your account. If your commits use an unverified email, shipnotes will find 0 activity. Fix by setting `git config --global user.email "<your-github-noreply-email>"` — find it at `https://github.com/settings/emails`.

## 4. Required: create a Slack Incoming Webhook

1. Open `https://api.slack.com/apps?new_app=1`
2. **From a manifest** → pick your workspace → paste this YAML:

   ```yaml
   display_information:
     name: shipnotes
     description: Posts your daily standup to a channel
   features:
     bot_user:
       display_name: shipnotes
       always_online: false
   oauth_config:
     scopes:
       bot:
         - incoming-webhook
   settings:
     socket_mode_enabled: false
   ```

3. **Next → Create**
4. Left sidebar → **Install App** → **Install to Workspace** → pick a channel (e.g. `#design` or a private one just for you) → **Allow**
5. Left sidebar → **Incoming Webhooks** → copy the **Webhook URL** (starts with `https://hooks.slack.com/services/...`)

## 5. Optional: Figma personal access token

If skipped, the bot won't include Figma activity (only GitHub + Calendar).

1. `figma.com/settings` → Personal access tokens → **Generate new token**
2. Name: `shipnotes`. Scopes: **File content: Read-only**, **Current user: Read-only**
3. Copy the token (shown only once)
4. Find your **team ID(s)**: open Figma → click your team in the left sidebar → URL is `figma.com/files/team/<TEAM_ID>/<team-slug>` — grab the `<TEAM_ID>` segment. You can list multiple, comma-separated.

## 6. Optional: Google Calendar OAuth

If skipped, the bot won't include meeting context.

Follow the same Google Cloud Console flow as a Gmail-API project, but enable the **Google Calendar API** and use scope `https://www.googleapis.com/auth/calendar.readonly`. After completing OAuth locally (run `python standup.py --dry-run` once to trigger the browser flow), base64-encode the resulting `token.json` and use it as the `GOOGLE_OAUTH_TOKEN_JSON` secret:

```bash
base64 -i token.json   # Mac
```

## 7. Add all of the above as GitHub Secrets

On your forked repo: **Settings → Secrets and variables → Actions → New repository secret**

| Secret name | Value | Required? |
|---|---|---|
| `GEMINI_API_KEY` | From step 2 | ✅ |
| `STANDUP_GITHUB_PAT` | From step 3 | ✅ |
| `STANDUP_GITHUB_USERNAME` | Your GitHub username (lowercase) | ✅ |
| `SLACK_WEBHOOK_URL` | From step 4 | ✅ |
| `FIGMA_TOKEN` | From step 5 | optional |
| `FIGMA_TEAM_IDS` | Comma-separated team IDs from step 5 | optional |
| `GOOGLE_OAUTH_TOKEN_JSON` | base64 of token.json | optional |
| `ANTHROPIC_API_KEY` | From console.anthropic.com (paid) | optional |
| `STANDUP_CONFIG_YAML` | base64 of a private config override | optional |

> If both `ANTHROPIC_API_KEY` and `GEMINI_API_KEY` are set, Claude wins. If only Gemini is set, it uses Gemini.

## 8. Adjust the schedule for your timezone

`.github/workflows/shipnotes.yml` ships with `cron: "30 3 * * 1-5"` — that's 09:00 IST. Edit the cron expression to your timezone (GitHub Actions cron runs in UTC). For 09:00 EST: `0 14 * * 1-5`. For 09:00 PST: `0 17 * * 1-5`.

## 9. Enable Actions and run it

1. Repo → **Actions** tab → enable workflows if prompted
2. **daily standup** workflow → **Run workflow** → pick `main` → **Run**
3. Watch the run. When it logs `Posted to Slack ✓` you're set.

From now on it runs at the top of every weekday morning automatically.

## Maintenance

- **Tuning prompt voice:** edit the `SYSTEM` string in `composer.py` and commit.
- **Adjusting what counts as activity:** edit `config.example.yaml` (max repos, calendar ignore patterns, max tokens), commit, and push.
- **Pausing:** disable the workflow from the Actions tab.

## Troubleshooting

- **GitHub returns 0 items but you committed yesterday** — your commits are attributed to a different account because of the author email. See the gotcha note in step 3.
- **Gemini returns 400 / API key invalid** — make sure you used the key from `aistudio.google.com`, not `cloud.google.com`. They're different.
- **Slack webhook 404 / 403** — webhook was deleted or moved; recreate at api.slack.com.

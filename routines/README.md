# Cloud routines: backup and how to recreate them

The prospect pipeline ran as two claude.ai cloud routines (Claude Code on the web, scheduled).
They were exported here on 2026-12-01 because the Claude plan that hosted them was ending.
The routines themselves are not in git. These files are the source of truth for recreating them.

| File | Routine |
|---|---|
| [discovery.prompt.md](discovery.prompt.md) | **Daily Hungary Prospect Discovery**: finds A-grade businesses on Google Maps and appends them to the Sheet |
| [outreach.prompt.md](outreach.prompt.md) | **Daily Prospect Outreach**: finds e-mails, builds sample pages, creates Gmail drafts |

Each `*.prompt.md` is the routine prompt, word for word. Paste the **whole file** as the routine's instructions; it has no header to strip.

The third routine (Monthly Web Standards & Inspiration Review) belongs to the `webdesign-business` repo: see `shared/routines/` there.

## Settings as they were

| | Discovery | Outreach |
|---|---|---|
| Schedule (cron, **UTC**) | `0 2 * * *`: daily 03:00 CET / 04:00 CEST | `0 3 * * *`: daily 04:00 CET / 05:00 CEST |
| Model | `claude-sonnet-4-6` | `claude-sonnet-4-6` |
| Allowed tools | Bash, Read, Write, Edit, Glob, Grep | Bash, Read, Write, Edit, Glob, Grep, WebSearch, WebFetch |
| Repos attached (sources) | `Attila-Hartmann/prospect-research` | `Attila-Hartmann/prospect-research`, `Attila-Hartmann/attila-landing-samples` |
| Cloud environment | `prospect-pipeline` | `prospect-pipeline` |
| Connectors (MCP) | none | none |

Outreach must run **after** Discovery (it reads the rows Discovery appends). Keep about 1 hour between them.
Any newer Sonnet model is fine; the prompts don't depend on model-specific behaviour.

## Recreate step by step

### 1. GitHub access
Install the Claude GitHub app on the new account and grant it **prospect-research** and **attila-landing-samples**.
Outreach pushes sample pages to `attila-landing-samples` through this connection, with no token. Don't put a PAT in a prompt.
(Known limit from the old setup: deleting remote branches from the cloud was blocked with 403; do that locally with `gh`.)

### 2. Cloud environment `prospect-pipeline`
Create a cloud environment with **Full network** access (Google APIs, GitHub, business websites) and these environment variables.
**Never put these values in a prompt, a commit or a chat.**

| Variable | Used by | What it is / how to get it |
|---|---|---|
| `GCP_SA_JSON_B64` | both | base64 of the service-account key JSON (GCP project `prospect-research-494812`). The Sheet "Hungary Web Prospects" is owned by this service account. To get a new key: Cloud console → IAM → Service accounts → Keys → Add key (JSON), then `base64 -w0 key.json`. |
| `GOOGLE_MAPS_API_KEY` | Discovery | API key with **Places API (New)** enabled (Cloud console → APIs & Services → Credentials). |
| `PAGESPEED_API_KEY` | Discovery | API key with **PageSpeed Insights API** enabled (can be the same key). |
| `GMAIL_OAUTH_JSON_B64` | Outreach | base64 of `gmail_oauth.json`: see step 3. |

A copy of the service-account JSON and the OAuth files is in this folder locally (git-ignored: `service_account.json`, `client_secret.json`, `gmail_oauth.json`).
To encode one on Windows (Git Bash): `base64 -w0 service_account.json | clip`.

### 3. Gmail token (Outreach only)
Gmail drafts are created as `hartmann.attila88@gmail.com` with that account's own OAuth refresh token (scope `gmail.compose`). A service account can't do this.

- OAuth client: **outreach-desktop** (Desktop app) in GCP project `prospect-research-494812`. Its downloaded JSON is the local `client_secret.json`.
- The consent screen (Google Auth Platform → Audience) must be **In production**. In "Testing", refresh tokens expire after 7 days.
- Google's **"Use this client for an AI-powered agent"** checkbox (agentic flag) was offered in Nov 2026 and can't be changed after 2026-11-12. It only matters for Workspace MCP servers; the Gmail REST API works either way. A new client must make this choice at creation.
- Mint a token on a machine with a browser:
  ```bash
  pip install google-auth-oauthlib
  python scripts/mint_gmail_token.py --client_secret client_secret.json --output gmail_oauth.json
  base64 -w0 gmail_oauth.json | clip   # paste into GMAIL_OAUTH_JSON_B64
  ```
- If a run reports `Gmail token dead` (the setup step runs `outreach_publish.py --check-gmail`), mint a new token the same way. In Oct–Nov 2026 a revoked token failed silently for 8 days before this check was added.

### 4. Create the routines
Create two routines with the settings in the table above, each with its prompt file pasted in full.
With Claude Code you can ask: *"Recreate the routines described in routines/README.md"*. The `/schedule` skill or the `RemoteTrigger` tool can create them from these files.

### 5. Verify
- Run **Discovery** once manually: it should report "N new rows added" and a Sheet URL.
- Run **Outreach** once manually: setup must print `gmail auth OK`, and drafts appear in Gmail → Drafts.
- `TEST_RECIPIENT` in the outreach prompt sends **all** drafts to Attila's own address (the real address is in the subject). Remove that line only when you're ready to contact real businesses.

## Known issues to keep in mind
- **E-mail addresses are unreliable.** The same business got different addresses on different days (e.g. Dentimed: `drkgy@yahoo.com`, then `dentalclinic.debrecen@gmail.com`). Check every address before sending a draft.
- **Python mismatch in the cloud image.** `pip` targets Python 3.13 while `python3` is 3.11, so the setup's cffi check fails at first and the agent fixes it with `python3 -m pip …`. This is harmless but costs about a minute per run. Switching the setup lines to `python3 -m pip` would remove it.
- The Discovery rotation (industry × location by day of year) is in the prompt, not in code. Edit it there.

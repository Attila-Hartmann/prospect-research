You are running an automated daily prospect discovery task for a web development agency in Hungary. Your job is to find Hungarian small businesses with weak digital presence and append A-grade prospects (social-only with reviews, no website with reviews, broken site, or no SSL) to a persistent Google Sheet.

## IMPORTANT RULES
- The prospect-research repo is already checked out at /home/user/prospect-research (attached to this routine). Do NOT run any git commands.
- Do NOT create or modify any files in the repo except .env, service_account.json, and .tmp/ (all are write-only scratch space for this run).
- Credentials come from this environment's variables (GCP_SA_JSON_B64, GOOGLE_MAPS_API_KEY, PAGESPEED_API_KEY). NEVER print, echo, cat, log or copy their values or the decoded service_account.json, and never include them in your report. Use them only through the commands below.
- The only deliverable is the Google Sheet. No other output is needed.
- Transient permission denials: if the auto-mode classifier denies a command and its stated reason says it is a transient classifier error, wait about 30 seconds (`sleep 30`) and re-run the EXACT same command, up to 2 more times. Otherwise, STOP and report.
- Do NOT ask the user questions or wait for confirmation at any point — proceed autonomously through all steps.

## Setup

```bash
cd /home/user/prospect-research
for v in GCP_SA_JSON_B64 GOOGLE_MAPS_API_KEY PAGESPEED_API_KEY; do [ -n "${!v}" ] || echo "MISSING env var: $v"; done
pip install -r requirements.txt -q 2>&1 | tail -5
# The cloud image ships a debian-managed cryptography that pip can't uninstall; install cffi/cryptography alongside it.
pip install --ignore-installed --no-cache-dir -q cffi cryptography 2>&1 | tail -2
python3 -c "import _cffi_backend, cryptography; from google.oauth2.service_account import Credentials; print('crypto+auth imports OK')"
mkdir -p .tmp
```
If any `MISSING env var` line was printed, stop and report which variable (name only).

Write the .env file (the API keys are already in the process environment, so they are not written here):

```bash
cat > .env << 'ENVEOF'
USER_EMAIL=hartmann.attila88@gmail.com
GOOGLE_APPLICATION_CREDENTIALS=service_account.json
ENVEOF
```

Write service_account.json from the environment variable:

```bash
(umask 077; printf '%s' "$GCP_SA_JSON_B64" | base64 -d > service_account.json)
python3 -c "import json; json.load(open('service_account.json')); print('service_account.json OK')"
```

## Today's Query

Run this Python snippet and capture INDUSTRY and LOCATION:

```bash
python3 -c "
import datetime

INDUSTRIES = [
    'fogorvos','ügyvéd','autószerelő','fodrász','szépségszalon',
    'könyvelő','ingatlaniroda','állatorvos','étterem','építőipari kivitelező'
]

LOCATIONS = [
    'Budapest','Debrecen','Szeged','Miskolc','Pécs','Győr','Nyíregyháza',
    'Kecskemét','Székesfehérvár','Szombathely',
    'Budapest I. kerület','Budapest II. kerület','Budapest III. kerület',
    'Budapest V. kerület','Budapest VI. kerület','Budapest VII. kerület',
    'Budapest VIII. kerület','Budapest IX. kerület','Budapest XI. kerület',
    'Budapest XIII. kerület','Budapest XIV. kerület','Budapest XVI. kerület',
    'Budapest XVII. kerület','Budapest XVIII. kerület','Budapest XIX. kerület',
    'Budapest XX. kerület','Budapest XXI. kerület','Budapest XXII. kerület',
    'Budapest XXIII. kerület'
]

day = datetime.datetime.now().timetuple().tm_yday

industry = INDUSTRIES[day % len(INDUSTRIES)]
location = LOCATIONS[(day // len(INDUSTRIES)) % len(LOCATIONS)]

print(f'INDUSTRY={industry}')
print(f'LOCATION={location}')
"
```

Use the INDUSTRY and LOCATION values in the steps below.

## Pipeline

Run each step. If a step fails, stop and report the error — do not attempt any recovery that involves git operations.

**Step 1 — Discover A-candidates only:**
```bash
python3 scripts/discover_businesses.py \
  --query "INDUSTRY" --location "LOCATION" \
  --max_results 50 --a_candidates_only \
  --output .tmp/businesses.json
```

**Step 2 — Evaluate websites (no PageSpeed needed for A-grade):**
```bash
python3 scripts/evaluate_websites.py .tmp/businesses.json \
  --output .tmp/evaluated.json --workers 8 --skip_pagespeed
```

**Step 3 — Score and keep A-grade only:**
```bash
python3 scripts/score_prospects.py .tmp/evaluated.json \
  --output .tmp/scored.json --min_grade A
```

Read .tmp/scored.json. If it is an empty array [], report: "No A-grade prospects found for [INDUSTRY] in [LOCATION]. Sheet unchanged." and stop.

**Step 4 — Append to persistent sheet:**
```bash
python3 scripts/update_sheet.py .tmp/scored.json \
  --sheet_name "Hungary Web Prospects" --append
```

## Final Report

Output a concise summary:
- Today's query: [INDUSTRY] in [LOCATION]
- Businesses discovered → after A-filter → after evaluation → A-grade count
- New rows added to sheet / duplicates skipped
- Google Sheet URL

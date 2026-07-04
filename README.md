# JobRadar

A fully automated job search system for the German market. It costs €0 to run.

Every morning at 08:00 Berlin time it fetches new postings from the Arbeitsagentur Jobsuche API (Germany's largest job database, over 800,000 listings, free public API), removes anything requiring B2+ German, scores every remaining job against your CV with Gemini, removes jobs you have already seen or applied to, updates a live dashboard, and emails you a digest.

Your only manual work: opening a job, clicking apply, and pasting one generated prompt into Claude for outreach drafts. That is roughly 15% of the workflow.

## How the pieces fit

1. `scripts/fetch_jobs.py` — searches 18 English and German title variants around Berlin plus Germany-wide remote roles, deduplicates against `seen.json` and `applied.json`, fetches full descriptions, applies the German-language hard gate.
2. `scripts/score_jobs.py` — sends jobs to Gemini in batches of 15 with truncated descriptions (token-efficient: a typical day is 5 to 8 small calls, comfortably inside the free tier). Returns a match %, a one-line honest fit note, and which CV version (DA or BA) to use.
3. `scripts/send_digest.py` — emails the day's matches to your Gmail.
4. `docs/index.html` — the dashboard on GitHub Pages. Mark jobs as applied (synced back to the repo so they never reappear), and when you open a job and come back, it asks "Did you apply?". Every job card has a "Copy Claude outreach prompt" button that pre-fills the outreach playbook trigger.
5. `.github/workflows/daily.yml` — the free scheduler.

## Setup (one time, about 20 minutes)

### Step 1 — Create the GitHub repo
1. Create a free account at https://github.com if you don't have one.
2. Create a new **private** repository won't work for free GitHub Pages, so create a **public** repo called `jobradar`. (Your CV content in `profile.md` is a summary, not the full CV. Remove anything you consider private.)
3. Upload all files from this folder keeping the structure (easiest: GitHub Desktop, or drag-and-drop via "Add file → Upload files", or `git push` from VS Code).

### Step 2 — Add your secrets
Repo → Settings → Secrets and variables → Actions → New repository secret:
- `GEMINI_API_KEY` — from https://aistudio.google.com/apikey (free tier is enough; your existing Gemini credit is more than enough).
- `GMAIL_ADDRESS` — your hamzrasheed Gmail address.
- `GMAIL_APP_PASSWORD` — Google Account → Security → 2-Step Verification → App passwords → create one for "Mail". This is NOT your normal password. https://myaccount.google.com/apppasswords

Then under the **Variables** tab add:
- `DASHBOARD_URL` — you'll get this in Step 3, come back and add it.

### Step 3 — Turn on the dashboard
Repo → Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder: `/docs` → Save.
Your dashboard will be live at `https://YOURUSERNAME.github.io/jobradar/` within a minute or two.

### Step 4 — Turn on the schedule
Repo → Actions tab → enable workflows → open "JobRadar daily run" → "Run workflow" to do the first run manually (the first run pulls the last 7 days of jobs; every run after that pulls only the last day). After this it runs itself every morning.

Note: GitHub cron runs in UTC. `0 6 * * *` is 08:00 Berlin in summer; switch the line in `daily.yml` to `0 7 * * *` when the clocks change in October.

### Step 5 — Let the dashboard write back
So that "Mark applied" syncs permanently: GitHub → Settings (your account) → Developer settings → Fine-grained personal access tokens → Generate new token → Repository access: only `jobradar` → Permissions: Contents = Read and write. Copy it, open your dashboard, click the ⚙ github button, paste `yourusername/jobradar` and the token. It stays in your browser only.

## Daily routine (your 15%)

1. 08:00 — digest email arrives, or open the dashboard.
2. Click "Open job ↗" on anything 70%+. Apply with the CV version shown on the badge.
3. Come back to the tab — it asks "Did you apply?" — click yes. The job moves to Applied and is excluded from all future searches.
4. Click "Copy Claude outreach prompt", paste into Claude in the Job hunting DE project, add the contact's name and title. You get the LinkedIn note and cold email in your style, ready to send.

## Tuning

- Add or remove titles in `config.json` → `search_terms`.
- Raise `min_score_to_show` to 55 if the board gets noisy.
- Add cities to `locations` if you widen the search.
- Edit `profile.md` whenever your CV changes — scoring quality follows it directly.

## Optional extensions (still free)

- **Apify** (free plan, $5 monthly credit): add the LinkedIn Jobs scraper or StepStone scraper as a second source. Run it from the Actions workflow via Apify's API and merge results into `new_jobs_raw.json`. Arbeitsagentur alone already mirrors most German postings, so treat this as a v2.
- **Adzuna API** (free key at https://developer.adzuna.com): a second aggregator source covering Indeed-style boards.

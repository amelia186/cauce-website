# SETUP.md: First-time setup for the Cauce website (instructions for Claude Code)

This file is for **you, Claude**. Amelia has pasted a message asking you to run this setup. She has zero coding experience and has never used Terminal before today. The only things she has done so far are install Claude Code and start it in this folder.

Read CLAUDE.md first. Its hard rules apply during setup too, except where a step below explicitly says otherwise.

---

## How to run this setup

- **Use a task list** with one item per step below, so she can see progress.
- **Track progress in `.claude/setup-progress.md`** (create it; it is gitignored). After each step, write the step number, what was done, and any values she gave you (domain, GitHub username, registrar, email yes/no, public/private choice). If she says "let's continue the setup where we left off," read this file and resume from the next unfinished step. Never redo a finished step without checking it first.
- **Do the work yourself.** Install tools, run commands, open web pages for her with `open <url>` (macOS) or `start <url>` (Windows).
- **Only hand her a step when it truly needs her**: creating an account, a CAPTCHA, a password, a browser approval, payment, a login at Namecheap or WordPress.com, or a command that needs her keyboard.
- **When she needs to type a command**, give her the exact line starting with `!` and tell her to type it right in this Claude window and press Enter (the `!` runs it as her in this terminal). If that doesn't work for an interactive command, tell her: press **Command (⌘) + N** to open a new Terminal window, paste the line there **without** the `!`, follow the prompts, then come back to this window and say "done."
- **Never ask her to install Homebrew or type her Mac password.** Use the no-password install methods in Step 1.
- After each step, tell her in one or two plain sentences what just happened and what's next.
- If a step fails twice, stop, explain simply, and suggest what to do. Don't loop.

---

## Step 0: Say hello and set expectations
Tell her, briefly: you'll do most of the work; she'll need to create two accounts and click a few things; it takes about an hour or two; she can stop any time and resume. Tell her that whenever she sees a permission question, she can say **Yes** if it matches what you just said you'd do.

Record her domain, registrar and email answer (from her first message) in `.claude/setup-progress.md`. If any are missing or "not sure," that's fine; you'll work it out in Step 10.

## Step 1: Install the tools (no admin password needed)
Check first: `uname -sm`, `git --version`, `node --version`, `gh --version`, `vercel --version`. Install only what's missing.

**macOS:**
1. **git:** if `git` is missing, run `xcode-select --install`. Before you run it, tell her a box will pop up asking to install "command line developer tools," that she should click **Install**, agree to the license, and wait (5 to 15 minutes). Then confirm `git --version` works.
2. **If `brew` already exists**, you may use it: `brew install gh node`, then `npm install -g vercel`. Otherwise use the steps below.
3. **Node.js (no sudo):** install a Node version manager into her home folder, for example fnm (`curl -fsSL https://fnm.vercel.app/install | bash -s -- --skip-shell`) and add its setup line to `~/.zshrc`, or nvm. Install the current LTS release. Confirm `node --version` and `npm --version` in a fresh shell (`zsh -lc 'node --version'`).
4. **GitHub CLI (no sudo):** download the latest macOS universal zip from https://github.com/cli/cli/releases/latest, unzip it, put the `gh` binary in `~/.local/bin`, and make sure `~/.local/bin` is on PATH in `~/.zshrc`. Confirm `gh --version`.
5. **Vercel CLI:** `npm install -g vercel`. Confirm `vercel --version`.
6. Make sure all four work in a fresh login shell. If her current Claude session can't see them yet, use full paths or `zsh -lc '...'` for the rest of the session, rather than asking her to restart.

**Windows:** use `winget install --id Git.Git -e`, `winget install --id GitHub.cli -e`, `winget install --id OpenJS.NodeJS.LTS -e`, then `npm install -g vercel`. If winget asks for admin approval, tell her to click **Yes** on the popup.

Set git identity if missing: `git config --global user.name "Amelia"` and ask her which email to use for `git config --global user.email`. Use the same email she uses for GitHub, once she has created the account.

## Step 2: Create her GitHub account
1. Ask whether she already has a GitHub account. If yes, skip to Step 3.
2. Run `open https://github.com/signup`. Tell her: enter her email, create a password, pick a username (suggest something like `amelia-cauce`), solve the little puzzle, then check her email for the code and enter it.
3. When GitHub offers **two-factor authentication**, encourage her to turn it on (the GitHub Mobile app is easiest).
4. Ask her for the username and record it.

## Step 3: Log in to GitHub from here
1. Ask her to type exactly this in this Claude window and press Enter:
   `! gh auth login --hostname github.com --git-protocol https --web`
2. Tell her what she'll see: a one-time code like `ABCD-1234`. She copies it, presses Enter, a browser opens, she pastes the code, clicks **Continue**, then **Authorize github**.
3. Use the new-Terminal-window fallback if needed.
4. Confirm with `gh auth status`, then run `gh auth setup-git` yourself.

## Step 4: Create her Vercel account and log in
1. Run `open https://vercel.com/signup`. Tell her: choose **Hobby**, enter her name, then click **Continue with GitHub** and **Authorize Vercel**.
2. Then ask her to type in this Claude window:
   `! vercel login`
   and choose **Continue with GitHub** if asked, approving in the browser. (Fallback: new Terminal window.)
3. Confirm with `vercel whoami`.

## Step 5: Look at the project
- Work out what kind of site this is (plain HTML, Next.js, Vite, Astro, etc.) from `package.json` and the folders. Tell her in one sentence.
- If there's a `package.json`, install and build once to confirm it works. Fix obvious problems; tell her if anything is broken.
- Replace `cauceadvisory.com` in CLAUDE.md and SETUP.md with her real domain (if known).

## Step 6: Create the GitHub repository
- If the folder is not a git repo, run `git init -b main`. Add a `.gitignore` that includes `node_modules`, `.env*`, `.vercel`, `.DS_Store`, `.playwright-mcp`, and `.claude/setup-progress.md`. Make the first commit.
- If an existing remote points to someone else's GitHub (for example Jason's), remove it: `git remote remove origin`.
- **Ask her one question:**
  > "GitHub only enforces the safety locks on private repositories if you're on GitHub Pro (about $4 a month). On the free plan, the locks only work if the repository is public, which means anyone could see the website's files (never your passwords or accounts, just the site's code). Which would you like: public and free, or private with GitHub Pro?"
  - If private: check `gh api user --jq .plan.name`. If it isn't `pro`, run `open https://github.com/settings/billing/plans`, tell her to click **Upgrade** on Pro, and wait for her to finish.
- Create it: `gh repo create cauce-website --source=. --push --public` (or `--private`).
- Create `staging` from `main` and push it: `git switch -c staging && git push -u origin staging && git switch main`.

## Step 7: Repository merge settings
```bash
gh api -X PATCH repos/OWNER/REPO \
  -F allow_squash_merge=true \
  -F allow_merge_commit=true \
  -F allow_rebase_merge=false \
  -F delete_branch_on_merge=true \
  -f squash_merge_commit_title=PR_TITLE \
  -f squash_merge_commit_message=PR_BODY
```
Merge commits stay switched on at the repo level only for the post-release sync (CLAUDE.md, section 4). The `main` ruleset allows squash only. On `staging`, CLAUDE.md hard rule 3 keeps every merge except the sync a squash.

## Step 8: Checks workflow and local guardrails
Because the rulesets don't exist yet, commit `checks.yml` directly to `main`, push, then fast-forward `staging` to match and push. This is the only time direct pushes are allowed. Add `.claude/settings.json` afterward, in Step 9, through a normal pull request.

**`.github/workflows/checks.yml`:**
```yaml
name: checks
on:
  pull_request:
    branches: [staging, main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: lts/*
      - name: Build the site
        run: |
          if [ -f package.json ]; then
            if [ -f package-lock.json ]; then npm ci; else npm install; fi
            npm run build --if-present
          else
            echo "Static site with no build step. Nothing to build."
          fi

  branch-rules:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Enforce branch flow
        env:
          BASE: ${{ github.base_ref }}
          HEAD_REF: ${{ github.head_ref }}
          HEAD_SHA: ${{ github.event.pull_request.head.sha }}
        run: |
          if [ "$BASE" = "main" ] && [ "$HEAD_REF" != "staging" ]; then
            echo "::error::Only the staging branch can be merged into main."
            exit 1
          fi
          if [ "$BASE" = "staging" ] && [ "$HEAD_REF" != "main" ]; then
            git fetch origin staging
            if ! git merge-base --is-ancestor origin/staging "$HEAD_SHA"; then
              echo "::error::This branch is behind staging. Update it from staging first, then push again."
              exit 1
            fi
          fi
          echo "Branch flow OK."
```
Adjust the Node version or build command if the site needs it.

**`.claude/settings.json`** (blocks Claude Code itself from dangerous commands):
```json
{
  "permissions": {
    "deny": [
      "Bash(git push origin main:*)",
      "Bash(git push origin staging:*)",
      "Bash(git push --force:*)",
      "Bash(git push -f:*)",
      "Bash(git push origin HEAD\\:main:*)",
      "Bash(git push origin HEAD\\:staging:*)",
      "Bash(gh api -X DELETE:*)",
      "Bash(gh api --method DELETE:*)"
    ]
  }
}
```
## Step 9: Turn on the safety locks (GitHub rulesets)
Create both with `gh api -X POST repos/OWNER/REPO/rulesets --input <file>.json`. The bypass list is empty on purpose, so the rules apply to everyone, including Amelia and you.

**`ruleset-main.json`:**
```json
{
  "name": "Protect main (live site)",
  "target": "branch",
  "enforcement": "active",
  "bypass_actors": [],
  "conditions": { "ref_name": { "include": ["refs/heads/main"], "exclude": [] } },
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    { "type": "required_linear_history" },
    { "type": "pull_request", "parameters": {
        "required_approving_review_count": 0,
        "dismiss_stale_reviews_on_push": false,
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": false,
        "allowed_merge_methods": ["squash"] } },
    { "type": "required_status_checks", "parameters": {
        "strict_required_status_checks_policy": true,
        "required_status_checks": [ { "context": "build" }, { "context": "branch-rules" } ] } }
  ]
}
```

**`ruleset-staging.json`:**
```json
{
  "name": "Protect staging (test site)",
  "target": "branch",
  "enforcement": "active",
  "bypass_actors": [],
  "conditions": { "ref_name": { "include": ["refs/heads/staging"], "exclude": [] } },
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    { "type": "pull_request", "parameters": {
        "required_approving_review_count": 0,
        "dismiss_stale_reviews_on_push": false,
        "require_code_owner_review": false,
        "require_last_push_approval": false,
        "required_review_thread_resolution": false,
        "allowed_merge_methods": ["squash", "merge"] } },
    { "type": "required_status_checks", "parameters": {
        "strict_required_status_checks_policy": false,
        "required_status_checks": [ { "context": "build" }, { "context": "branch-rules" } ] } }
  ]
}
```

Why: `main` is squash only, needs both checks, and must be fully up to date with staging (strict), which blocks anything except staging from going live. `staging` is not strict, because strict would block the post-release sync; the `branch-rules` check enforces "up to date with staging" for work branches instead. `merge` is allowed on staging only for that sync.

Delete the two JSON files afterward (don't commit them). Prove the locks work: make a throwaway local commit on a temporary branch, run `git push origin <temp-branch>:main`, confirm GitHub rejects it, then delete the temporary branch. Tell her: "Your live site is now locked. Only approved changes from your test site can reach it."

Finally, add `.claude/settings.json` (Step 8) on a new branch and take it through the normal flow: pull request into `staging`, then release to `main`, then sync. This doubles as a first test of the locks.

## Step 10: Connect Vercel
1. `vercel link` (create a new project called `cauce-website` under her account).
2. `vercel git connect`. If the Vercel GitHub app isn't installed yet, open the link it prints and tell her to click **Install** and allow access to `cauce-website`.
3. Make sure the **production branch is `main`**. If you can't confirm it from the CLI, tell her: Vercel dashboard → cauce-website → **Settings** → **Environments** (or **Git**) → Production Branch = `main`.
4. Trigger a first production deploy and give her the `*.vercel.app` link. Celebrate briefly: her site is online.
5. Tell her: preview and test links need a Vercel login to view, which keeps them private. Also tell her once, plainly: Vercel's free Hobby plan is meant for personal, non-commercial sites, so since Cauce is a business she should consider Vercel Pro. Let her decide.
6. After Vercel has posted a status on a pull request, check its exact name with `gh pr checks <number>` (usually `Vercel`) and add it as a third required check to both rulesets with `gh api -X PUT repos/OWNER/REPO/rulesets/<id> --input ...`.

## Step 11: Test site address (staging domain)
1. `vercel domains add cauceadvisory.com`, `vercel domains add www.cauceadvisory.com`, `vercel domains add staging.cauceadvisory.com`.
2. Connect `staging.cauceadvisory.com` to the **`staging` git branch**, using the CLI or Vercel API if possible. If not, tell her: Vercel dashboard → cauce-website → **Settings** → **Domains** → **Edit** next to staging.cauceadvisory.com → environment **Preview**, Git Branch `staging` → **Save**.
3. Set `www` to redirect to the bare domain (or the other way, if she prefers; default to no-www).
4. Explain that these addresses start working after Step 12.

## Step 12: Move the domain to Vercel
Always use the exact values Vercel shows in **Settings → Domains** (or `vercel domains inspect cauceadvisory.com`). The values below are common defaults, not guarantees.

### 12a. Protect her email first
If she said yes or not sure to email at the domain, ask her to log in to Namecheap or WordPress.com and open the DNS records page for the domain (give her the clicks below), then take a screenshot and paste it here, or read the records out. Write down every `MX`, email `TXT` (SPF, DKIM, DMARC, verification) and email `CNAME` record. If her email is provided by WordPress.com or Namecheap itself, explain that moving nameservers can affect it, and choose Option B unless you can recreate the records with confidence.

- Namecheap DNS page: **Domain List** → **Manage** → **Advanced DNS**.
- WordPress.com DNS page: **Upgrades** (or **Settings**) → **Domains** → click the domain → **DNS records**.

### 12b. Option A (default): point nameservers to Vercel
1. Recreate any email records in Vercel first, for example `vercel dns add cauceadvisory.com '@' MX <server> <priority>` and `vercel dns add cauceadvisory.com '@' TXT "<value>"`.
2. Tell her how to change the nameservers (her login is needed):
   - **Namecheap:** **Domain List** → **Manage** → **Nameservers** → **Custom DNS** → `ns1.vercel-dns.com` and `ns2.vercel-dns.com` → green ✓ to save.
   - **WordPress.com:** **Domains** → the domain → **Name servers** → turn off "Use WordPress.com name servers" → enter `ns1.vercel-dns.com` and `ns2.vercel-dns.com` → **Save**.
3. Tell her it can take minutes up to 48 hours. Check with `vercel domains inspect cauceadvisory.com` and `dig NS cauceadvisory.com +short`. She can close Claude and come back later.

### 12c. Option B: keep DNS where it is, add records
At the Namecheap or WordPress.com DNS page, have her:
- Remove any old `A` record for `@` and old `CNAME` for `www` that point to the old site.
- Add `A`, Host `@`, Value `76.76.21.21` (or what Vercel shows).
- Add `CNAME`, Host `www`, Value from Vercel.
- Add `CNAME`, Host `staging`, Value from Vercel.
- Leave all email records alone.

### 12d. After it works
- Confirm `https://cauceadvisory.com` and `https://staging.cauceadvisory.com` load and have the padlock.
- Tell her not to cancel any old WordPress plan until the new site has worked for a few days and she has saved anything she wants from the old one.
- Transferring the domain *registration* to Vercel is optional and not needed. If she asks: unlock the domain, get the auth code, then Vercel dashboard → Domains → Transfer In. It costs about a year of renewal and isn't allowed within 60 days of registering or transferring a domain.

## Step 13: Practice run and finish
1. Do one tiny, harmless change with her using the everyday workflow in CLAUDE.md (for example fixing a typo or adding a comment): branch → pull request to staging → checks → preview link → her approval → squash merge → test site → her "go live" → pull request staging → main → squash merge → sync.
2. Mark setup complete in `.claude/setup-progress.md`.
3. Tell her setup is done, and remind her of the three phrases from README.md: describe a change, "Looks good, approved," and "Please put staging live."

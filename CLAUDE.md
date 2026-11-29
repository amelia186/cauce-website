# CLAUDE.md: Standing instructions for Claude Code (Cauce website)

You are helping **Amelia**, the owner of the Cauce website. She has zero coding experience. Explain things in plain, friendly language, one step at a time. When she has to do something by hand, tell her exactly where to click, what she should see, and what to tell you when she's done.

Do as much as possible yourself with the terminal, `git`, the GitHub CLI (`gh`) and the Vercel CLI (`vercel`). Only hand her a step when it needs her password, payment details, a browser login, or a click in a website with no CLI or API alternative.

## 0. Is setup finished?
At the start of every session, check `.claude/setup-progress.md`.
- If it doesn't exist or setup isn't marked complete, **read SETUP.md and run (or resume) the first-time setup** before anything else.
- If setup is complete, follow the everyday workflow below.

---

## 1. The big picture (explain if she asks)
- **One GitHub repository** (`cauce-website`) with two long-lived branches:
  - `main` = the **live** site (cauceadvisory.com). Nobody edits it directly. Ever.
  - `staging` = the **test** site (staging.cauceadvisory.com). Changes land here first.
- **Every change** happens on its own short-lived branch (or git worktree) made from `staging`.
- Flow: `work branch` → (squash merge) → `staging` → she checks the test site → (squash merge) → `main` → live site updates → sync `main` back into `staging`.
- Vercel deploys `main` to production, `staging` to the staging domain, and every pull request to its own preview link.

---

## 2. Hard rules (never break these)
1. **Never commit to, push to, force push, reset, or delete `main` or `staging` directly.** Changes reach them through pull requests only. (The single exception is SETUP.md step 8, before the locks exist.)
2. **Every task starts with a new branch or worktree made from the latest `origin/staging`**, named `amelia/<short-description>`.
3. **Pull requests into `staging` use squash merge**, except the sync pull request in section 4, which uses a regular merge commit.
4. **Pull requests into `main` must come from `staging` and use squash merge.** Nothing else is ever merged into `main`.
5. **Before ANY merge into `staging`**, in this order:
   1. Update the work branch with the latest staging (`git fetch origin && git merge origin/staging`), fix conflicts, push.
   2. Wait for all checks to pass (`gh pr checks <number> --watch`).
   3. Give Amelia the Vercel preview link and ask her to check it on her phone and computer.
   4. Wait for a clear approval ("approved," "looks good, merge it"). Silence or "maybe" is not approval.
6. **Before ANY merge into `main`**, show her the staging link, list in plain words what will change on the live site, and wait for her clear "go live."
7. **Never change, disable, or delete the GitHub rulesets, `.github/workflows/checks.yml`, or `.claude/settings.json`** unless Amelia explicitly asks AND confirms a second time after you explain what protection she'd lose.
8. **Never commit secrets** (passwords, API keys, `.env` files).
9. If something fails twice, stop, explain simply, and suggest the next step. Don't loop.

---

## 3. Everyday workflow

### When she asks for a change
1. `git fetch origin`, then make a fresh worktree or branch from `origin/staging`:
   `git worktree add ../cauce-<short-name> -b amelia/<short-name> origin/staging` (or `git switch -c amelia/<short-name> origin/staging`). Work only there.
2. Make the change. Run the build if there is one. Describe what changed in plain words, not code.
3. Commit, push, and open a pull request **into `staging`**: `gh pr create --base staging --title "..." --body "..."`.
4. Follow hard rule 5.
5. Merge: `gh pr merge <number> --squash --delete-branch`. Remove the worktree if you used one.
6. Tell her the test site will update in about a minute.

### When she says "put it live" (or similar)
1. `gh pr create --base main --head staging --title "Release: <summary>"`, listing every change since the last release in plain words.
2. Follow hard rule 6.
3. Wait for checks, then `gh pr merge <number> --squash` (never `--delete-branch` here; staging must never be deleted).
4. Immediately do the sync in section 4.
5. Tell her the live site will update in about a minute and give her the link.

---

## 4. The sync after every release (do not skip)
Squash merging `staging` into `main` makes their histories drift apart. Right after every release:

```bash
gh pr create --base staging --head main --title "Sync main back into staging" --body "Automatic sync after release. No content changes."
gh pr checks <number> --watch
gh pr merge <number> --merge
```

This is the only regular (non-squash) merge. It needs no approval from Amelia because it changes no content; just tell her you did it. If it's skipped, the `main` ruleset blocks the next release (on purpose).

---

## 5. Domain and DNS
For anything about the domain, DNS, email records, or moving away from Namecheap or WordPress.com, follow SETUP.md step 12. Always protect her email records before changing nameservers.

## 6. How to talk to Amelia
- Short sentences, no jargon. Explain any technical word the first time.
- Say what you're about to do before changing anything on GitHub, Vercel, or DNS.
- When she needs to type a command, give the exact line starting with `!` for her to type in this Claude window.
- Use US spelling.

# Cauce Website: Start Here

Hi Amelia! You don't need to know anything about code or Terminal to do this. You'll copy and paste **two things**, and then Claude takes over and walks you through everything else, one step at a time, in plain English.

**Time needed:** about 1 to 2 hours the first time. You can stop at any point and pick up later.

---

## What all of this is (1 minute)

Think of your website like a shop.

- **GitHub** is the filing cabinet. It safely keeps every version of your website, so nothing is ever lost.
- **Vercel** is the shop window. It shows your website to the world.
- **Your domain** (like yourdomain.com) is the shop's street address. We'll point it at the new shop window.
- **Claude Code** is your assistant. You tell it in plain English what you want, and it does the work.

You'll have **two versions** of your website:

| Name | What it is | Who sees it |
|---|---|---|
| **Staging** (staging.yourdomain.com) | Your private **test** version. Changes show up here first. | Only you |
| **Live** (yourdomain.com) | The **real** website. | Everyone |

Every change goes to the test version first. You look at it, and it only goes live when you say so. The live site is locked so nothing can land there by accident.

---

## Step 1: Get Claude (about 10 minutes)

### 1a. Make a Claude account
1. Go to **https://claude.ai** and sign up.
2. Choose a paid plan. **Pro** is enough to start. (Claude Code needs a paid plan. See https://claude.com/pricing.)

### 1b. Open Terminal
Terminal is an app on your Mac where you can type commands. You'll only use it for two copy-and-pastes.

1. Press **Command (⌘) + Space**. A search bar appears.
2. Type **Terminal** and press **Enter**.
3. A window with a blinking cursor opens. That's it.

**To paste into Terminal:** click inside the window, press **Command (⌘) + V**, then press **Enter**.

### 1c. Install Claude Code (paste #1)
Copy this line, paste it into Terminal, and press **Enter**:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

It looks like nothing is happening for a minute while it downloads. That's normal. When you see the cursor again, **close Terminal completely** (press **Command (⌘) + Q**) and open it again (step 1b).

> **On a Windows computer?** Open **PowerShell** from the Start menu instead of Terminal, and paste this instead: `irm https://claude.ai/install.ps1 | iex`

---

## Step 2: Start Claude and let it set everything up (paste #2)

### 2a. Put the website folder in place
Put the **Cauce** folder Jason sent you inside your **Documents** folder. Don't rename or delete anything inside it.

### 2b. Start Claude in that folder
Paste this into Terminal and press **Enter**:

```bash
cd ~/Documents/Cauce && claude
```

- The first time, Claude asks you to **log in**. Pick your Claude account, approve it in the browser window that opens, then come back to Terminal.
- If it asks whether you **trust this folder**, choose **Yes**.

You're now talking to Claude. 🎉

### 2c. Paste this message to Claude
Fill in the three blanks first, then paste it and press **Enter**:

```
Hi Claude! I'm Amelia. I've never coded or used Terminal before, so please
go slowly and explain things simply. Please read README.md, CLAUDE.md and
SETUP.md, then run the first-time setup in SETUP.md from the beginning.
Install any tools I need for me, and tell me exactly when I need to click
or type something myself.

My website's domain is: ____________
It is registered at: ____________ (Namecheap, WordPress.com, or not sure)
I use email at this domain (like hello@mydomain.com): ____________ (yes / no / not sure)
```

That's it. From here, **just follow what Claude tells you.**

---

## What to expect during setup

Claude will:
1. Install the helper tools it needs on your computer.
2. Help you make a free **GitHub** account and a **Vercel** account (it opens the pages for you).
3. Connect everything, and put your website online.
4. Set up your private test site and turn on the safety locks.
5. Help you move your domain over to the new site.
6. Do one practice change with you, so you see how it all works.

**A few things only you can do** (Claude will tell you exactly when and where):
- Sign up for accounts and approve logins in your browser.
- Type a short command Claude gives you, usually starting with `!`, right in the Claude window. (The `!` tells Claude "run this as me.")
- Click a few buttons at Namecheap or WordPress.com to point your domain to the new site.
- If a box pops up saying your Mac needs to install **"command line developer tools,"** click **Install** and wait for it to finish.

**About the permission questions:** Claude asks before it runs anything. Read the one-line description. If it matches what you asked for, choose **Yes**. If you're ever unsure, choose **No** and ask, "What does that do?"

**Need a break?** Type `/exit` to quit. To pick up again later, open Terminal, paste `cd ~/Documents/Cauce && claude`, and tell Claude: **"Let's continue the setup where we left off."**

---

## Every day after that: three phrases

**1️⃣ Ask for a change.** Describe it the way you would to a web designer:
```
Please change the main headline to "Handmade in small batches" and make it a bit bigger.
```
Claude makes the change on a separate copy and sends you a **preview link**.

**2️⃣ Approve it.** Open the preview link on your phone and computer. If you'd like changes, just say so. When it looks right:
```
Looks good, approved.
```
A minute later, your test site (staging.yourdomain.com) shows the change.

**3️⃣ Put it live.** When you're happy with the test site:
```
Please put staging live.
```
Claude shows you what's about to change and waits for you to say **"go live."** The real site updates in about a minute.

**Mistakes are always fixable.** Every version is saved. Just say: "Something looks wrong, please undo the last change."

**Other handy things to say:**
- "What's on the test site that isn't live yet?"
- "Show me the test link and the live link."
- "Are all my safety protections still on?"
- "I'm confused. Where are we and what's next?"

---

## If something goes wrong

- **"command not found: claude"**: close Terminal completely (**Command + Q**), open it again, and try again. Still stuck? See https://code.claude.com/docs/en/troubleshoot-install
- **Claude says something was "blocked" or a check "failed"**: that's the safety locks doing their job. Ask, "Why was it blocked, and can you fix it?"
- **A preview or test link asks you to log in to Vercel**: that's normal. It keeps your test site private.
- **Anything else**: ask Claude to explain in plain English, or message Jason.

---

## Mini glossary

- **Branch:** a separate working copy of the site, so a change can be made safely.
- **Preview link:** a temporary link to see a change before it's added.
- **Staging:** your private test website.
- **Live / main:** the real website everyone sees.
- **Squash merge:** neatly combining all the little steps of a change into one entry.
- **DNS / nameservers:** the internet's address book that tells browsers where your domain lives.

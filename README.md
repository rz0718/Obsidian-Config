# Obsidian Vault + GitHub Sync — SOP

## How It Works

Each vault is a git repository synced to a private GitHub repo. The **Obsidian Git** community plugin handles everything automatically — committing, pushing, and pulling every 10 minutes in the background. The `.obsidian/` config folder is tracked in git, so all settings and plugins sync across devices automatically. 

---

## Part 1 — Create a New Vault (do once)

### 1. Create the GitHub repo

- Go to github.com → **New repository**
- Name it (e.g. `Obsidian-LLMResearch`)
- Set to **Private**
- **Do not** initialize with README
- Click **Create repository**, copy the repo URL

### 2. Init the vault locally

```bash
mkdir ~/Documents/YOUR-VAULT-NAME
cd ~/Documents/YOUR-VAULT-NAME

git init
git branch -M main
echo ".DS_Store" > .gitignore
git add .gitignore
git commit -m "init vault"

git remote add origin https://github.com/YOUR_USERNAME/YOUR-VAULT-NAME.git
git push -u origin main
```

### 3. Open in Obsidian

- Obsidian → **Open folder as vault** → select the folder
- Obsidian creates `.obsidian/` automatically 
- If you want to skip the manual setups for 4 and 5, we can just download this .obsidian/ folder. 

### 4. Install Obsidian Git plugin

- **Settings → Community plugins → Turn on community plugins**
- Browse → search `Obsidian Git` → Install → Enable

### 5. Configure Obsidian Git

Go to **Settings → Obsidian Git** and set:


| Setting               | Value                    |
| --------------------- | ------------------------ |
| Vault backup interval | `10` minutes             |
| Auto push interval    | `10` minutes             |
| Auto pull interval    | `10` minutes             |
| Commit message        | `vault backup: {{date}}` |
| Date format           | `YYYY-MM-DD HH:mm:ss`    |
| Pull before push      | ✅                        |
| Sync method           | Merge                    |


### 6. Commit and push the Obsidian config

```bash
git add .obsidian/
git commit -m "add obsidian config and git plugin"
git push
```

The vault is now fully set up. All future devices just need to clone.

---

## Part 2 — Set Up on a New Device (repeat per machine)

### Prerequisites (one-time per machine)

Ensure git credentials are configured so push/pull don't prompt for a password:

```bash
# Option A: macOS Keychain
git config --global credential.helper osxkeychain

# Option B: GitHub CLI (recommended)
brew install gh
gh auth login
```

Also set git identity if not already global:

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### Clone and open

```bash
git clone https://github.com/YOUR_USERNAME/YOUR-VAULT-NAME.git ~/Documents/YOUR-VAULT-NAME
```

- Open Obsidian → **Open folder as vault** → select the cloned folder
- When prompted: click **Trust author and enable plugins**
- Done — all settings, plugins, and notes are live

---

## Part 3 — Daily Multi-Device Usage

**Switching from one machine to another:**

1. On the machine you're leaving — wait for auto-push or manually trigger: `Cmd+P` → `Obsidian Git: Create backup`
2. On the new machine — wait for auto-pull (up to 10 min) or manually: `Cmd+P` → `Obsidian Git: Pull`

**Rules to avoid conflicts:**

- Don't edit the same note on two devices at the same time
- If a conflict does occur, resolve it in terminal:

```bash
cd ~/Documents/YOUR-VAULT-NAME
git status          # see conflicted files
# edit the file to resolve, then:
git add .
git commit -m "resolve conflict"
```

- `workspace.json` conflicts (open tabs/layout) are safe to discard: `git checkout --theirs .obsidian/workspace.json`

---

## Quick Reference


| Task              | How                                                  |
| ----------------- | ---------------------------------------------------- |
| Manual backup     | `Cmd+P` → `Obsidian Git: Create backup`              |
| Manual pull       | `Cmd+P` → `Obsidian Git: Pull`                       |
| Check sync status | Bottom status bar in Obsidian                        |
| New device setup  | `git clone <url>` → open in Obsidian → trust plugins |



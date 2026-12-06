# Module 0 – Lab Setup

## Goal
Set up a Linux workspace on Windows and connect it to GitHub securely.

## Key commands
- `wsl --install -d Ubuntu` – install Ubuntu on Windows (WSL 2)
- `wsl -l -v` – list installed Linux distros and their WSL version
- `sudo apt update && sudo apt upgrade -y` – update packages
- `code .` – open the current folder in VS Code (connected to WSL)
- `explorer.exe .` – open the current Linux folder in Windows File Explorer
- `ssh-keygen -t ed25519 -C "email"` – create an SSH key pair
- `ssh -T git@github.com` – test the GitHub SSH connection
- `git init` – turn a folder into a Git repository (creates `.git/`)
- `git remote add origin <url>` – link the local repo to GitHub
- `git push -u origin main` – first push; sets the default upstream

## What I learned
- SSH keys come in pairs: the **private key** stays on my machine,
  the **public key** (`.pub`) goes to GitHub or a server.
- The `.git` folder IS the repository – it stores all history.
- Linux files live at `\\wsl.localhost\Ubuntu\home\siam\` on Windows.
  Keep projects inside Linux (not `/mnt/c`) for speed and correct permissions.
- Git save cycle: `git status` → `git add .` → `git commit -m "..."` → `git push`

## Problems I hit
1. **`fatal: not a git repository`** – I forgot `git init`.
   Fix: ran `git init` inside the project folder.
2. **`ERROR: Repository not found`** – the repo didn't exist on GitHub yet.
   Fix: created an empty `devops-lab` repo on GitHub, then pushed again.
3. **"GitHub does not provide shell access"** – not an error; it means SSH auth works.

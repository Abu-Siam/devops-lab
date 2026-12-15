# Git workflow for this repo

Commands to get this repo, save your own work, and keep it up to date.
Replace `<your-username>` with your GitHub username.

## First time only
### 1. Set your identity
    git config --global user.name "Your Name"
    git config --global user.email "you@example.com"
    git config --global init.defaultBranch main

### 2. Connect to GitHub with SSH (no password prompts)
    ssh-keygen -t ed25519 -C "you@example.com"   # press Enter for defaults
    cat ~/.ssh/id_ed25519.pub                    # copy this
GitHub → Settings → SSH and GPG keys → New SSH key → paste. Then test:

    ssh -T git@github.com                        # "Hi <your-username>!"

### 3. Get the repo
Your own copy: click **Fork** on GitHub, then

    git clone git@github.com:<your-username>/devops-lab.git
    cd devops-lab

## Every lesson: save and push your work
    cd ~/devops-lab
    git pull                       # get the latest first
    git status                     # what changed? (no .env files!)
    git add .                      # stage everything
    git commit -m "Module X Lesson Y: short description"
    git push                       # upload to GitHub

## Useful checks
| Command | What it shows |
|---|---|
| `git status` | changed, new and staged files |
| `git diff` | exact line changes not yet staged |
| `git log --oneline -10` | last 10 commits |
| `git remote -v` | where `push` goes |

## Fixing common problems
| Problem | Fix |
|---|---|
| `rejected ... fetch first` on push | `git pull --rebase` then `git push` |
| Asked for a password on push | remote uses HTTPS: `git remote set-url origin git@github.com:<your-username>/devops-lab.git` |
| `Permission denied (publickey)` | SSH key not added to GitHub (see step 2) |
| Typo in the last commit message (not pushed yet) | `git commit --amend -m "new message"` |
| Staged a file by mistake | `git restore --staged <file>` |
| Throw away local edits to a file | `git restore <file>` ⚠️ can't be undone |
| Committed a secret | revoke/rotate the secret immediately, then remove the file and add it to `.gitignore` |

## Keep secrets out
    echo "*.env" >> .gitignore
    git status    # check before every commit

## Commit message style
`Module 1 Lesson 3: processes, signals and systemd notes`
Short, says what was added. One commit per lesson.

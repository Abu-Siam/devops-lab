# Module 1 – Lesson 2: Permissions, Users and Groups

## The big idea
Linux is a multi-user system. Every file has ONE owner and ONE group,
and every running program runs AS a user. Permissions decide who can do what.
Goal: **principle of least privilege** – give each user/program only the access it needs.

## Reading `ls -l`
    -rwxr-x--- 1 siam devteam 74 Dec 10 hello.sh
    │└owner┘└group┘└others    └owner └group

| Part | Meaning |
|---|---|
| first char | `-` file, `d` directory |
| `rwx` (owner) | read, write, execute |
| `r-x` (group) | group members can read + execute |
| `---` (others) | everyone else: no access |

## Permission numbers (r=4, w=2, x=1)
| Number | Permissions | Use |
|---|---|---|
| 755 | rwxr-xr-x | scripts, folders |
| 644 | rw-r--r-- | normal files |
| 750 | rwxr-x--- | shared with a team group only |
| 600 | rw------- | secrets, SSH private keys, `.env` |
| 700 | rwx------ | private folders (`~/.ssh`) |

## Key commands
| Command | What it does |
|---|---|
| `chmod 600 file` / `chmod +x file` | change permissions |
| `chown user:group file` | change owner and group |
| `stat -c "%U %G %a" file` | show owner, group, permission number |
| `whoami` / `id` | current user / UID, GID and groups |
| `groups <user>` | groups a user belongs to |
| `getent group <name>` | members of a group |
| `sudo adduser deployer` | create a user |
| `sudo groupadd devteam` | create a group |
| `sudo usermod -aG devteam deployer` | add user to group (`-a` = append, don't forget it!) |
| `su - deployer` / `sudo -u deployer cmd` | act as another user |

## How Linux checks access (first match wins)
1. Is the process's user the **owner**? → use owner permissions
2. Else, is the user in the file's **group**? → use group permissions
3. Else → use **others** permissions
- `root` (UID 0) bypasses all checks – use `sudo` only when needed.
- To reach a file, a user needs `x` on **every folder in the path**.
- Files really store **numbers** (UID/GID), not names – this causes
  "Permission denied" with Docker volumes later.

## `bash script.sh` vs `./script.sh`
- `bash script.sh` → the program run is `/bin/bash`; it only **reads** the script → needs `r`.
- `./script.sh` → the kernel runs the file itself → needs `x`. It reads the
  **shebang** (`#!/bin/bash`) to choose the interpreter.
- Folders mounted `noexec` (e.g. some `/tmp`) block `./script.sh`.

## Why it matters in DevOps
- nginx runs as `www-data`, PostgreSQL as `postgres` → a hacked service can't touch others' files.
- Never run apps as root; create a dedicated user (`deployer`, `appuser`).
- `sudo` group = admins; `docker` group = can run Docker.
- SSH refuses private keys readable by others → keys must be `600`.
- `chmod 777` on a server = anyone can modify or replace files → security hole.

## Secrets and Git
- `.env` files hold secrets → `chmod 600 .env`
- Add `*.env` to `.gitignore` so secrets never reach GitHub.
- If a key is ever exposed (chat, screenshot, commit) → **revoke and rotate it immediately**.

## Problems I hit
1. **`hello.sh` was `-rw-r--r--` but still ran** – I used `bash hello.sh`,
   which only needs read. `./hello.sh` failed until `chmod +x`.
2. **`practice/` folder missing** – Lesson 1 files were never created.
   Fix: checked with `ls`, recreated with `mkdir -p`.

## Interview answers
- *Why is chmod 777 bad?* Anyone on the system can edit or replace the file,
  e.g. inject code into a script that later runs as a privileged user.
- *Difference between chown and chmod?* chown changes WHO owns it;
  chmod changes WHAT they can do.

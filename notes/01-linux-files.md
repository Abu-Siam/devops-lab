# Module 1 – Lesson 1: Files & Navigation

## Key commands
| Command | What it does |
|---|---|
| `pwd` | Show current directory |
| `ls -la` | List all files (including hidden) with details |
| `cd ~` / `cd ..` / `cd -` | Home / up one level / previous folder |
| `mkdir -p a/b/c` | Create nested folders |
| `touch file` | Create an empty file |
| `echo "x" > file` | Write to a file (overwrites) |
| `echo "x" >> file` | Append to a file |
| `cat file` | Print a file |
| `cp` / `mv` / `rm` | Copy / move or rename / delete |
| `tree` | Show folder structure |
| `head -5` / `tail -5` | First / last 5 lines |
| `tail -f app.log` | Follow a log live |
| `wc -l file` | Count lines |
| `grep ERROR file` | Find lines containing ERROR |
| `grep -c ok file` | Count matching lines |
| `less file` | Scroll a file (`/word` to search, `q` to quit) |

## What I learned
- **Relative path** (`practice/config`) starts from where I am now.
  **Absolute path** (`~/devops-lab/practice/config`) works from anywhere.
- `>` overwrites, `>>` appends – mixing them up can wipe a config file.
- `rm -rf` has no recycle bin. Always check `pwd` first.
- `tail -f` + `grep` are the first tools for debugging a server.

## Problems I hit
1. **`cd: practice: No such file or directory`** – the folder was never created
   (I skipped Lesson 1). Fix: checked with `ls`, then ran `mkdir -p`.
2. **`practice/config/app.conf: No such file or directory`** – I was already
   inside `practice/`, so the relative path pointed to `practice/practice/...`.
   Fix: `cd ~/devops-lab` first, or use `config/app.conf`.
3. A pasted `# comment` wrapped onto a new line and ran as a separate command.
   Lesson: don't paste comments into the terminal.

## Debugging habit
When a path fails → run `pwd` and `ls` first.

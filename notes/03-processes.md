# Module 1 – Lesson 3: Processes, Signals and systemd Services

## The big idea
Every running program is a **process** with a PID, a user and a parent.
PID 1 is **systemd**, which starts and supervises everything else.
Real apps run as **services** so they survive logout, crashes and reboots.

## Finding and watching processes
| Command | What it does |
|---|---|
| `ps aux` | all processes: user, PID, CPU%, MEM%, command |
| `pgrep -a name` | PIDs + commands matching a name |
| `ps -p 1 -o comm=` | name of PID 1 (should be `systemd`) |
| `top` / `htop` | live view (M = sort by memory, P = by CPU) |
| `nproc` | number of CPU cores |
| `free -h` / `df -h` | memory / disk usage |

**Load average** higher than `nproc` for a long time = machine overloaded.

## Foreground vs background
| Command | What it does |
|---|---|
| `cmd &` | run in background, prompt comes back immediately |
| `jobs` | list background jobs (`[1] 4821` = job number, PID) |
| `Ctrl+Z` / `bg` / `fg %1` | pause / resume in background / bring to front |
| `cmd > out.log 2>&1 &` | background job with output sent to a file |
| `nohup cmd &` / `disown %1` | keep running after the terminal closes |

Background jobs die when the terminal closes → use systemd for real apps.

## Signals
| Signal | No. | Meaning | Sent by |
|---|---|---|---|
| SIGINT | 2 | interrupt | Ctrl+C |
| SIGTERM | 15 | shut down cleanly (default) | `kill PID` |
| SIGKILL | 9 | die now, no cleanup | `kill -9 PID` |
| SIGHUP | 1 | reload config | `kill -HUP PID` |

- `pkill name` kills by name.
- Always try `kill` first; `-9` only if it won't die.
- `docker stop` = SIGTERM, wait 10s, then SIGKILL.

## Who is using a port?
    ss -tulpn | grep 8080     # TCP, UDP, listening, process, numeric

## systemd service file (`/etc/systemd/system/myweb.service`)
| Section / line | Meaning |
|---|---|
| `[Unit] Description=` | friendly name shown in `status` |
| `After=network.target` | start after the network step |
| `[Service] User=` | run as a normal user, not root |
| `WorkingDirectory=` | folder to start in |
| `ExecStart=` | the command that starts the app |
| `Restart=always` + `RestartSec=3` | self-healing: restart 3s after a crash |
| `[Install] WantedBy=multi-user.target` | start at boot in normal server mode (needs `enable`) |

A copy of my service file is in `practice/webapp/myweb.service`.

## systemctl and journalctl
| Command | What it does |
|---|---|
| `sudo systemctl daemon-reload` | reload after creating/editing a service file |
| `sudo systemctl start / stop / restart myweb` | control it now |
| `sudo systemctl enable / disable myweb` | start (or not) at every boot |
| `sudo systemctl enable --now myweb` | enable + start in one go |
| `systemctl status myweb` | is it active? PID, memory, uptime |
| `journalctl -u myweb -f` | live logs for the service |

- `enable` = creates a symlink in `multi-user.target.wants/`.
- Targets: `rescue` → `network` → `multi-user` (servers) → `graphical` (desktop).
- Need a working internet connection at startup? Use
  `Wants=network-online.target` + `After=network-online.target`.

## Reading `systemctl status`
- **Loaded:** file found; `enabled` / `disabled` = starts at boot or not.
- **Active:** `active (running)` good; `failed` or `auto-restart` = crash-looping.
- **Main PID**, **Memory**, **CPU** – first things to check when debugging.
- **CGroup** – the box systemd puts the process in. Docker uses the same feature.

## Self-healing test
    pgrep -a -f "http.server 9090"
    sudo kill -9 <PID>
    sleep 4; systemctl status myweb   # new PID → Restart=always works
Same idea as Docker `restart: always` and Kubernetes restarting crashed pods.

## Problems I hit
1. **WSL without systemd** – `systemctl` fails with "System has not been booted
   with systemd". Fix: `echo -e "[boot]\nsystemd=true" | sudo tee /etc/wsl.conf`,
   then `wsl --shutdown` in PowerShell.
2. **`sudo echo ... > /etc/file` gives Permission denied** – the redirect runs as
   my user, not root. Fix: `... | sudo tee /etc/file` (`tee -a` to append).

## Interview answers
- *kill vs kill -9?* `kill` sends SIGTERM so the app can close files and DB
  connections cleanly. `kill -9` (SIGKILL) can't be caught: instant death,
  risk of corrupted data. Try SIGTERM first.
- *start vs enable?* `start` runs it now; `enable` runs it at every boot.
- *First step when a service misbehaves?* `systemctl status`, then `journalctl -u <name>`.

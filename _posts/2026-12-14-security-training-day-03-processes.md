---
title: "Day 03 — Processes, Services and Listening Sockets"
date: 2026-12-14 00:05:00 -0800
categories: [Security Training]
tags: [SecurityTraining, Week01, Linux, Processes]
day: 3
---

Permissions told you what a file allows. Today is about what is actually *running*:
which user owns each process, what binary it really is, how a service got started,
and which network sockets are open — with a reason for every one.

This is the day the lab stops being read-only for twenty minutes. You will write a
small systemd unit, harden it, measure the hardening, and remove it. Rollback is
written before the first command.

Index: [agentbrief.pages.dev/training](https://agentbrief.pages.dev/training/).

---

## 1. Reading a process list

```bash
ps aux | head -n 5
USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root         1  0.0  0.1 167592 11832 ?        Ss   Dec10   0:04 /sbin/init splash
root       412  0.0  0.0  15420  2016 ?        Ss   Dec10   0:00 /usr/sbin/cron -f
anthony   2281  0.0  0.1  16640  9100 pts/0    Ss   06:02   0:00 -bash
```

Six columns carry most of the security value:

| Column | Meaning | Why you care |
|---|---|---|
| `USER` | owning account | a service running as `root` when it should not |
| `PID` | process id | everything else keys off it (`/proc/<pid>`) |
| `PPID` | parent pid (in `ps -ef`) | parentage explains how it started |
| `STAT` | state | `Z` zombie, `T` stopped, `S` sleeping, `R` running |
| `START` | when it started | a process started at 03:00 on a Sunday is a question |
| `COMMAND` | argv | **can be rewritten by the process** — see `/proc` |

`ps -ef --forest` shows the tree, which is how you connect an interactive shell to
the daemon that spawned it:

```bash
ps -ef --forest | less
```

### `/proc` is ground truth

`ps` reads `/proc` and reformats it, and a process can change its own `argv` (many
daemons do, to look like `[kworker]`). The kernel's copy in `/proc` is what you should
trust:

```bash
ls -l /proc/1/exe                  # the actual binary, even if argv lies
cat /proc/1/cmdline | tr '\0' ' '   # argv as the kernel recorded it
readlink /proc/1/cwd                # working directory
sudo cat /proc/1/environ | tr '\0' '\n'
sudo ls -l /proc/1/fd | head        # open files, sockets, pipes
cat /proc/1/status | head -n 8      # Uid, Gid, Threads, CapEff
```

`CapEff` in `status` is the process's *effective capability set*. For a root service
it is `000001ffffffffff` (everything). A hardened service has a handful of bits. That
hex string is the most honest single measure of what a process could do if it were
compromised.

Deleting the binary does not stop a running process — the inode stays open, and
`/proc/<pid>/exe` shows `(deleted)`. That is how malware survives `rm`.

---

## 2. Services: systemd in five commands

```bash
systemctl status ssh                # state, main pid, last log lines
systemctl list-units --type=service --state=running
systemctl cat ssh                   # the unit file + all drop-ins
systemctl is-enabled ssh            # does it start at boot?
systemctl list-unit-files --state=enabled
```

`systemctl status` output:

```
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; enabled; preset: enabled)
     Active: active (running) since Thu 2026-12-10 06:01:12 PST; 12h ago
   Main PID: 812 (sshd)
      Tasks: 1 (limit: 4655)
     CGroup: /system.slice/ssh.service
             └─812 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"
```

Read it in this order: **Loaded** (which file, enabled?), **Active** (running since
when?), **Main PID** (the pid to inspect), **CGroup** (every process it owns — forked
children included).

### stop vs kill vs disable vs mask

| Command | Effect | Reversible by |
|---|---|---|
| `systemctl stop x` | stops now, still starts at boot | `start` |
| `systemctl disable --now x` | stops now and removes boot symlink | `enable` |
| `systemctl mask x` | symlinks the unit to `/dev/null`; cannot start at all | `unmask` |
| `kill <pid>` | sends a signal to one process | restart the service |
| `kill -9 <pid>` | SIGKILL, no cleanup | restart; container restarts entirely |

Prefer `systemctl stop` on services: it sends SIGTERM to the whole cgroup, waits, and
then SIGKILLs if needed. `kill -9` on the main pid leaves forked children running —
that is how you end up with a "stopped" service still holding port 80.

### Why `User=` is the whole ballgame

A unit with no `User=` runs as **root**. A network daemon running as root means any
memory-corruption bug in it is instant root. The fix is not "patch faster", it is:

```ini
[Service]
User=www-data
Group=www-data
```

...plus the hardening directives in section 5. Ubuntu's packaged units mostly do this
already; third-party installers and hand-written units frequently do not.

---

## 3. Listening sockets: the exposure map

```bash
sudo ss -tulpn
Netid State  Recv-Q Send-Q Local Address:Port  Peer Address:Port Process
udp   UNCONN 0      0      127.0.0.53:53       0.0.0.0:*     users:(("systemd-resolve",pid=611,fd=13))
tcp   LISTEN 0      4096   0.0.0.0:22          0.0.0.0:*     users:(("sshd",pid=812,fd=3))
tcp   LISTEN 0      511    127.0.0.1:631       0.0.0.0:*     users:(("cupsd",pid=990,fd=7))
```

- `-t` TCP, `-u` UDP, `-l` listening only, `-p` process (needs root), `-n` numeric.
- `0.0.0.0:22` — every IPv4 interface. Reachable from the network.
- `127.0.0.1:631` — loopback only. Not reachable from outside this host.
- `[::]:443` — all IPv6; often dual-stack, so it also accepts IPv4.

The security habit: for every `0.0.0.0` / `[::]` listener, write one line saying why
it must be reachable. If you cannot write that line, the socket is a finding — even
if the service is patched. Exposure is the multiplier from Day 01's risk formula.

Without root, the Process column is empty for sockets you do not own:

```bash
ss -tulpn | grep -c 0.0.0.0        # still works: the address is not privileged
sudo lsof -i -P -n | grep LISTEN   # alternative with process names
```

> Containers change this picture. A socket in `0.0.0.0` inside a container namespace
> is only reachable if the host publishes it. Check both layers before calling
> something exposed — Week 07 makes this precise for Azure.

---

## 4. Correlating processes to sockets

Three commands, in this order, answer "what is this port?":

```bash
sudo ss -tulpn 'sport = :8080'
sudo ls -l /proc/<pid>/exe
systemctl status $(systemctl list-units --type=service --no-legend | awk '{print $1}' | head -1)
```

For anything systemd manages:

```bash
systemctl status $(ss -tulpnH 'sport = :8080' | grep -o 'pid=[0-9]*' | cut -d= -f2) 2>/dev/null || echo "not a unit process"
```

That last form is ugly on purpose: **not every process belongs to a unit**. A binary
started by hand, a cron job, a container runtime — `systemctl status` will not find
them, and that gap is exactly where unaudited services live.

---

## 5. Hardening a unit, and measuring it

systemd can constrain a service far beyond `User=`:

| Directive | Effect |
|---|---|
| `NoNewPrivileges=yes` | the service cannot gain privileges via SUID or file caps |
| `ProtectSystem=strict` | `/usr`, `/boot`, `/etc` read-only to the service |
| `ProtectHome=yes` | `/home`, `/root`, `/run/user` invisible |
| `PrivateTmp=yes` | its own `/tmp`, isolated from other services |
| `ReadWritePaths=/var/lib/app` | the only writable path it needs |
| `CapabilityBoundingSet=` | drop all capabilities, add back only what is required |
| `RestrictAddressFamilies=AF_INET AF_INET6` | no raw sockets, no netlink |
| `SystemCallFilter=@system-service` | restrict the syscall surface |
| `DynamicUser=yes` | allocate a transient uid; no account to leak |

Measure with:

```bash
systemd-analyze security ssh.service
```

It prints per-directive exposure and an overall score from `9.6 UNSAFE` to `0.0`
(perfect). That number is a defensible "before/after" for a hardening change.

---

## 6. Lab: 30 minutes, one reversible change

Do this on the lab VM, not on anything that matters.

**Step 1 — process inventory (read-only)**

```bash
ps -eo user,pid,ppid,stat,etime,cmd --sort=-%cpu | head -n 15
ps -eo user --no-headers | sort | uniq -c | sort -rn
```

Write down: how many processes run as `root`, and how many as `anthony`. A desktop VM
with 120 root processes is normal; the same count on a server is a question.

**Step 2 — pick a root process and interrogate it**

```bash
sudo ls -l /proc/1/exe
sudo tr '\0' ' ' < /proc/1/cmdline; echo
sudo grep -E '^(Uid|Gid|CapEff):' /proc/1/status
```

Decode `CapEff` — all `f`s means full capability. Note it.

**Step 3 — unit state for something real**

```bash
systemctl status ssh --no-pager
systemctl cat ssh | head -n 25
systemctl is-enabled ssh
```

Answer: does the unit set `User=`? (No — `sshd` forks and drops privileges itself.
That is a valid design, and worth knowing: not every daemon uses systemd's `User=`.)

**Step 4 — the exposure table**

```bash
sudo ss -tulpn | column -t
```

Build the table below and fill it in from your own output:

| Port | Address | Process | Why is it listening? | Reachable from network? |
|---|---|---|---|---|
| 22 | 0.0.0.0 | sshd | remote admin — required | yes |
| 53 | 127.0.0.53 | systemd-resolve | local stub resolver | no |
| 631 | 127.0.0.1 | cupsd | printing, local only | no |

Any row you cannot justify in column 4 is Day 03's finding.

**Step 5 — write a unit (the state change)**

```bash
sudo tee /etc/systemd/system/lab-web.service >/dev/null <<'EOF'
[Unit]
Description=Lab web server (training only)
After=network.target

[Service]
DynamicUser=yes
ExecStart=/usr/bin/python3 -m http.server 8080 --bind 127.0.0.1 --directory /tmp
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
RestrictAddressFamilies=AF_INET

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now lab-web
systemctl status lab-web --no-pager
```

Expected: `active (running)`, and `ss -tulpn | grep 8080` shows `127.0.0.1:8080` —
loopback only. The service runs as a dynamic uid, not `root`:

```bash
ps -o user,pid,cmd -C python3
systemd-analyze security lab-web | tail -n 3
```

Expected score: roughly `2.5`–`4.0 MEDIUM` (not perfect — `SystemCallFilter` is absent).
Now remove the hardening lines one at a time, `daemon-reload`, restart, and watch the
score rise. That delta is the lesson.

**Step 6 — rollback (do this, do not skip it)**

```bash
sudo systemctl disable --now lab-web
sudo rm /etc/systemd/system/lab-web.service
sudo systemctl daemon-reload
sudo systemctl reset-failed
```

Verify it is gone:

```bash
systemctl status lab-web 2>&1 | head -n 2
ss -tulpn | grep 8080 || echo "port closed"
```

---

## 7. Verification

1. Which `/proc` file proves what binary a process is actually running?
2. What does `STAT` value `Z` mean, and what is the parent's responsibility?
3. Difference between `systemctl stop` and `kill -9` on the main pid?
4. What does `0.0.0.0:22` mean versus `127.0.0.1:22`?
5. Why does `ss -tulpn` show no process names without root?
6. Which directive stops a service from re-gaining privileges through SUID?
7. What did `systemd-analyze security` report before and after hardening?

---

## 8. Completion checklist

- [ ] Process count per user recorded
- [ ] `CapEff` decoded for at least one root process
- [ ] Exposure table filled with a justification for every `0.0.0.0` listener
- [ ] `lab-web` created, started, observed on loopback only
- [ ] Security score captured, then a second score after removing hardening
- [ ] Rollback done and verified (unit gone, port closed)
- [ ] I can name one service on the lab box that runs as root without needing to

---

## What's next

Day 04: authentication and logging — tracing a login attempt end to end in
`journalctl` and `/var/log/auth.log`, hardening `sshd_config` safely (including
`sshd -t` before any restart), recognizing a failed-login burst, and mapping the
Linux evidence to Windows 4624/4625/4672.

If a step here behaved differently on your distro, note it. `sshd` dropping privileges
itself instead of using `User=` is exactly the kind of detail that makes one host
differ from the next, and the difference is worth a sentence in your notes.

{% include training-nav.html %}

---
title: "Day 01 — Security Foundations, Your Lab, and First Contact with Linux"
date: 2026-12-10 06:00:00 -0800
categories: [Security Training]
tags: [SecurityTraining, Week01, Linux, Fundamentals]
day: 1
---

This is day one of an eight-week, forty-day security engineering course. One post
per weekday, in order, no skipping ahead: each day assumes the day before it was
actually done, not read.

The starting point is deliberately not "hacking". It is vocabulary and evidence.
An experienced Windows administrator already enforces confidentiality, integrity
and availability every day — the gap is naming what you already do, and learning
where to look on a Linux box when something goes wrong. Linux comes first because
every security tool, container and cloud control speaks it.

Index and the full calendar: [agentbrief.pages.dev/training](https://agentbrief.pages.dev/training/).

---

## The CIA triad: three promises a system makes

Every control in security exists to keep one of three promises.

| Promise | Plain meaning | You already do this | Linux tool you will meet |
|---|---|---|---|
| **Confidentiality** | Only the right people can read it | NTFS/share ACLs, BitLocker, TLS | file modes, `umask`, `chmod` |
| **Integrity** | It has not been silently changed | file screens, GPO enforcement, hashing | `sha256sum`, package signatures |
| **Availability** | It works when it is needed | RAID, backups, clustered roles | `systemctl status`, `df` |

Two things this table teaches immediately:

- **A control usually protects one promise and can hurt another.** Full-disk
  encryption protects confidentiality; lose the recovery key and it destroys
  availability. That trade-off _is_ security work.
- **"Secure" is not a property.** "Secure against what, for which promise?" is the
  useful question.

An NTFS ACE granting `Domain Admins: Full Control` is a confidentiality control. A
file-screen GPO is an integrity control. A DFS replica is an availability control.
Same triad, different console.

---

## Threat, vulnerability, exposure, risk

These four words get used interchangeably in meetings, which is why so many risk
registers are useless.

- **Threat** — someone or something with the intent and capability to cause harm.
  Not under your control.
- **Vulnerability** — a weakness a threat can use. Unpatched SMB, a reused local
  admin password, `PermitRootLogin yes`.
- **Exposure** — whether the weakness is reachable. An unpatched server on an
  isolated VLAN is a vulnerability without exposure.
- **Risk** — the combination, as a number you can defend:

```
risk = likelihood × impact
```

Both scored 1–5, giving 1–25. Practical bands: 1–4 low, 5–9 medium, 10–15 high,
16–25 critical. The score is not science; the conversation required to produce it
is the point, because it forces someone to name the threat and the impact.

Worked example — a file server with SMBv1 still enabled:

| Factor | Score | Why |
|---|---|---|
| Likelihood | 4 | SMBv1 exploitation is commodity; a scanner will find it |
| Impact | 4 | File server = data integrity and availability loss |
| **Risk** | **16 — critical** | Fix this week, not this quarter |

Same server, no route from any untrusted network:

| Factor | Score | Why |
|---|---|---|
| Likelihood | 2 | Reachable only from an already-compromised host |
| Impact | 4 | Unchanged |
| **Risk** | **8 — medium** | Still fix it, but it queues behind the 16s |

Same vulnerability. Different exposure. Different number. That is the whole skill.

---

## Authentication vs authorization

The most common confusion in security, and it maps cleanly onto AD.

- **Authentication (authn)** — proving who you are. Password, smart card, Kerberos
  ticket, certificate. "Is this really Anthony?"
- **Authorization (authz)** — what that identity may do. Group membership, ACLs,
  role assignments, sudoers. "May Anthony read this share?"

| Action | Authn | Authz |
|---|---|---|
| Logging on to the domain | Kerberos AS-REQ/TGS-REQ (or NTLM fallback) | — |
| Opening `\\fs01\finance` | — | NTFS + share ACL check |
| Running `gpupdate` as admin | UAC elevation prompt | Local Administrators membership |
| Connecting to SQL Server | SQL/Windows auth | Server roles, database roles |

Two consequences worth internalizing now:

1. **A successful logon is not access.** Event 4624 means authentication succeeded.
   Whether that account can read anything is decided by ACLs.
2. **Most "hacks" are authorization failures with valid credentials.** Phishing
   succeeds at authn, then moves laterally because authz is too broad.

---

## The Linux side: your first ten minutes

You are not learning Linux from scratch today — you are learning to observe it.
Everything below is read-only.

### The shell and the prompt

The **shell** reads a line of text, runs a program, prints the result. `bash` is the
default on most distributions. The prompt is not part of the OS; it is text the
shell prints when ready. `$` means a normal user, `#` means root.

```bash
anthony@lab:~$ whoami
anthony
```

`~` is your home directory. `whoami` prints the account the shell runs as — the
first fact in any investigation, because it decides what you are allowed to see.

### The filesystem is one tree

Windows has drives. Linux has **one tree** starting at `/`, with other disks mounted
into it.

| Path | Holds | Why a security person cares |
|---|---|---|
| `/etc` | configuration | misconfiguration lives here (sshd, sudoers, passwd) |
| `/var/log` | logs | the evidence trail |
| `/home` | user data | the thing ransomware encrypts |
| `/tmp` | world-writable temporary files | classic staging area; often `noexec` for a reason |
| `/usr` | programs and libraries | SUID binaries hide in here |
| `/proc` | live kernel/process state | `/proc/<pid>/` shows what a process _is_ |
| `/root` | root's home | off-limits, and should be |

Navigation, four commands:

```bash
pwd                  # where am I
ls -l                # what is here, with permissions
cd /var/log          # move
cd ~                 # back home
```

`ls -l` output:

```
-rw-r----- 1 root shadow  8342 Dec  9 02:14 auth.log
drwxr-xr-x 2 root root    4096 Dec  8 18:00 apt
```

### Reading a permission string

```
-  rw-  r--  ---
^  ^    ^    ^
|  |    |    +-- other  (everyone else)
|  |    +------- group  (the file's group)
|  +------------ owner  (the file's owner)
+--------------- type: - file, d directory, l symlink
```

`r` = 4, `w` = 2, `x` = 1. Add per triple: `rw-` = 6, `r--` = 4, `---` = 0 → `640`.

So `-rw-r----- root:shadow` reads: owner root can read and write; group shadow can
read; everyone else gets nothing. That is the correct mode for `/etc/shadow`, the
file holding password hashes.

Compare `/etc/passwd`, mode `644`, world-readable and holding no hashes — only `x`
where the hash used to be. That split is the original "move the secret to a separate
file" design.

> On WSL2, `ls -l /etc/shadow` shows drvfs metadata, not a real Linux filesystem.
> Run permission labs on a VM (or on pwn.college) when the exact mode matters.

### Why this is a security lesson

Every Linux privilege escalation is some version of: _a file or process runs with
more rights than the person invoking it_. A SUID binary, a wildcard `sudo` rule, a
service started as root with a writable config, a cron job in a world-writable
directory. Day 01 gives you the vocabulary to see it; Days 02–03 give you the tools
to find it.

---

## Logging: the first place you look

Security work is mostly reading evidence. The authentication log is the entry point.

```bash
sudo tail -n 5 /var/log/auth.log        # Debian/Ubuntu
journalctl -n 5 --no-pager              # systemd-only hosts
journalctl -u ssh -n 5 --no-pager       # just sshd
```

A failed SSH login looks like this (fictional values):

```
Dec  9 02:11:07 lab sshd[2411]: Failed password for invalid user admin from 203.0.113.45 port 51422 ssh2
Dec  9 02:11:09 lab sshd[2413]: Failed password for invalid user oracle from 203.0.113.45 port 51488 ssh2
Dec  9 02:11:11 lab sshd[2415]: Connection closed by invalid user test 203.0.113.45 port 51502 [preauth]
```

Read left to right: **when · host · daemon[pid] · event · account · source**.

Three questions turn a line into a finding:

1. **Is the source expected?** An internal RFC1918 address at 02:00 is a different
   story from a hosting-provider IP.
2. **Is the account real?** `invalid user admin` means the username does not exist —
   a scanner, not a targeted attack.
3. **Is it one event or a pattern?** One failure is a typo. Forty in two minutes
   from one IP is password guessing.

Windows bridge — same questions, different IDs:

| Linux evidence | Windows equivalent |
|---|---|
| `Failed password` | 4625 (failed logon) |
| `Accepted password` / `Accepted publickey` | 4624 (successful logon; logon type matters) |
| sudo / root session start | 4672 (special privileges assigned) |

Learn the method once; it transfers.

---

## Your lab

You need a disposable Linux box. Either works:

- **WSL2** — `wsl --install -d Ubuntu` in an elevated PowerShell, then `wsl`.
  Fastest, but not a real filesystem for permission labs.
- **A VM** — VirtualBox/VMware/Hyper-V, Ubuntu Server 24.04 LTS, 2 vCPU, 4 GB RAM,
  25 GB disk, host-only or NAT. Correct permissions, and snapshot it before Day 02.

Then, at [pwn.college](https://pwn.college/dojos):

1. Accept the rules (they ask that solutions are not published — keep notes local).
2. Start with the **Start Here** dojo; it teaches the platform.
3. Then **Linux Luminarium** (17 modules, 128 challenges) — the shell and permissions
   material Days 01–02 draw on.

Do not finish Linux Luminarium today. Do the first module and stop; the dojo rewards
spacing.

---

## Hands-on: six commands, six expected answers

Run these on the lab box, never on a work machine.

```bash
whoami && id                      # who am I, and which groups do I inherit?
uname -a                          # kernel + build: the first fact in any Linux triage
ls -l /etc/passwd /etc/shadow     # two files, two different permission stories
stat -c '%A %U:%G %n' /etc/shadow # owner, group and mode in one line
tail -n 20 /var/log/auth.log      # first auth events (Ubuntu/Debian; journalctl elsewhere)
journalctl -n 20 --no-pager       # same idea on a systemd-journal-only host
```

Expected on Ubuntu 24.04:

```
uid=1000(anthony) gid=1000(anthony) groups=1000(anthony),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev)
Linux 6.8.0-45-generic x86_64
-rw-r--r-- 1 root root    2841 Dec  9 02:03 /etc/passwd
-rw-r----- 1 root shadow  1450 Dec  9 02:03 /etc/shadow
-rw-r----- root:shadow /etc/shadow
```

Read `groups=` carefully: `27(sudo)` is why `sudo` works — an **authorization**
decision made before you type a password. On RHEL-family systems the shadow line is
`----------. 1 root root` (mode 000): even root reads it only because root bypasses
permission checks. Two distros, two designs, same goal.

Then find the privilege candidates:

```bash
find /usr -xdev -type f -perm -4000 | head -10
```

```
/usr/bin/passwd
/usr/bin/sudo
/usr/bin/su
/usr/bin/chsh
/usr/bin/newgrp
```

```bash
ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 68208 Mar 14  2024 /usr/bin/passwd
```

The `s` where the owner's `x` should be is **SUID**: the binary runs with the
_owner's_ rights (root), not yours. That is how a normal user changes their own
password inside a root-owned file. A SUID binary you did not expect is a finding —
Day 02 teaches how to evaluate it instead of panicking.

---

## Completion checklist

- [ ] I can state the CIA triad and give one control per promise from my own systems
- [ ] I can score a risk as likelihood × impact and justify both numbers
- [ ] I can explain authn vs authz without using the word "access"
- [ ] I can decode any `ls -l` string into owner/group/other permissions
- [ ] I know why `/etc/shadow` is not world-readable
- [ ] I found at least one authentication event on the lab box
- [ ] I completed the first Start Here module on pwn.college
- [ ] I can say what I did _not_ understand, in one sentence

---

## What's next

Day 02 opens the permission model properly: `/etc/passwd` versus `/etc/shadow`,
uid/gid, `umask`, SUID/SGID/sticky, and a hunt for world-writable files on your own
lab box. It publishes tomorrow (weekday schedule).

If something in this post did not land, name it now — a one-sentence gap is the most
useful input the next post can get.

{% include training-nav.html %}

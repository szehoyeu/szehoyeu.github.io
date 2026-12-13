---
title: "Day 02 — Linux Users, Groups and Permissions You Can Actually Read"
date: 2026-12-11 00:05:00 -0800
categories: [Security Training]
tags: [SecurityTraining, Week01, Linux, Permissions]
day: 2
---

Day 01 ended on a permission string. Today the model behind it: who a process is,
which groups it inherits, what `umask` does before you ever touch `chmod`, and why
SUID exists at all.

This is the day that stops being theory. Every Linux privilege escalation is a
permissions mistake somewhere — a file that is writable by too many, a binary that
borrows root, a directory that lets you delete what you should not. You cannot find
those until reading modes is as fast as reading English.

Index: [agentbrief.pages.dev/training](https://agentbrief.pages.dev/training/).

---

## 1. Where accounts actually live

Two files, two jobs, and the split is the security lesson.

```bash
head -n 3 /etc/passwd
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
```

Seven colon-separated fields:

| # | Field | Meaning | Security relevance |
|---|---|---|---|
| 1 | `root` | username | what logs show and what you audit |
| 2 | `x` | password placeholder | the real hash is in `/etc/shadow` |
| 3 | `0` | **uid** | `0` is root — the only uid that matters absolutely |
| 4 | `0` | **gid** (primary group) | default group for new files |
| 5 | `root` | GECOS comment | free text, often stale |
| 6 | `/root` | home directory | a wrong home changes what a service can read |
| 7 | `/bin/bash` | login shell | `/usr/sbin/nologin` = cannot log in interactively |

Field 3 is where audits start. On a normal Ubuntu box:

- `0` → root, exactly one account should hold it
- `1–999` → system/service accounts (created by packages)
- `1000+` → human accounts on Ubuntu (RHEL starts humans at 1000 too, but service
  accounts are often below 200)

A second uid-0 account is a backdoor, not a configuration choice. That single check
catches more real intrusions than most scanners.

```bash
awk -F: '$3 == 0 {print $1}' /etc/passwd     # must print only: root
awk -F: '$3 >= 1000 && $7 !~ /nologin|false/ {print $1, $7}' /etc/passwd
```

The second line lists human accounts with a real shell. Anything unexpected there
is worth a sentence in your notes.

### `/etc/shadow`

```bash
sudo head -n 1 /etc/shadow
root:*:20345:0:99999:7:::
```

Nine fields; the ones that matter today:

| Field | Example | Meaning |
|---|---|---|
| 2 | `*` | password state: `*` or `!` = locked/no password, `$y$...` = real hash |
| 3 | `20345` | days since 1970 the password was last changed |
| 4 | `0` | minimum days before it can be changed again |
| 5 | `99999` | maximum days before it must change |
| 8 | (empty) | account expiry (days since epoch); empty = never |

Modes are the other half of the story:

```bash
stat -c '%A %U:%G %n' /etc/passwd /etc/shadow
-rw-r--r-- root:root /etc/passwd
-rw-r----- root:shadow /etc/shadow
```

Ubuntu: `640 root:shadow`. RHEL family: `----------` (000), relying on root's
permission bypass plus SELinux. Both are correct for their distro. A shadow file
that is `644`, or owned by a non-root user, is a critical finding — that is a full
offline crack of every local password.

> Do not `chmod` these files, and do not paste hashes into chat tools. Read the mode
> and the field layout; never the secret.

---

## 2. Users, groups and what a process inherits

```bash
id
uid=1000(anthony) gid=1000(anthony) groups=1000(anthony),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev)
```

- **uid** — the kernel's identity for you. Names are a convenience for humans.
- **gid** — your *primary* group, assigned to new files you create.
- **supplementary groups** — every additional group; the kernel checks all of them
  for access.

That means access is `owner OR any of my groups OR other`, evaluated in that order
with the first match winning. Two consequences people get wrong:

1. **Owner permissions beat group permissions.** If a file is `-rw------- anthony
   developers`, being in `developers` does not help you — you are the owner, and the
   owner triple decides.
2. **Group membership is read at logon.** `usermod -aG sudo anthony` does not affect
   your current shell. Log out and back in (or `newgrp`) before testing.

`sudo` is authorization, not authentication: your password proves *who* you are
(authn); the `sudo` entry or group membership decides *what* you may run (authz).

```bash
sudo -l                 # what am I allowed to run as root?
sudo -l -U anthony      # same question about another account (needs root)
```

Read `sudo -l` output obsessively. `(ALL) NOPASSWD: ALL` is a full root grant with
no password prompt; a wildcard rule such as
`(root) NOPASSWD: /usr/bin/systemctl restart *` is a well-known escalation path
because the argument is attacker-controlled. Day 06 comes back to this.

---

## 3. `chmod`: two syntaxes, one model

| Symbolic | Meaning |
|---|---|
| `u`, `g`, `o`, `a` | user (owner), group, other, all |
| `+`, `-`, `=` | add, remove, set exactly |
| `r`, `w`, `x`, `s`, `t` | read, write, execute, SUID/SGID, sticky |

```bash
chmod u+x script.sh          # owner may execute
chmod g-w notes.txt          # remove group write
chmod o= secret.key          # other gets nothing
chmod 640 notes.txt          # octal: owner rw, group r, other none
chmod -R 750 shared/         # recursive: be careful with directories
```

Octal is just the three triples added up:

```
r=4  w=2  x=1

rw-  = 6        r-x = 5        r-- = 4
-w-  = 2        --x = 1        --- = 0
```

Directories change the meaning of the bits, and this is where most people guess:

| Bit | On a file | On a directory |
|---|---|---|
| `r` | read contents | list names |
| `w` | modify contents | create, rename, delete entries |
| `x` | execute | enter / traverse |

So a directory that is `rw` but not `x` (`-rw-rw----` on a dir) is a trap: you can
list names and still cannot open any of them. And `w` on a directory is stronger
than `w` on a file — it lets you delete files you cannot read.

---

## 4. `umask` — the permissions you did not choose

New files start at `666`, new directories at `777`, then the **umask** is subtracted:

```bash
umask
0022
```

| Base | Umask | Result |
|---|---|---|
| `666` file | `022` | `644` (`rw-r--r--`) |
| `777` dir | `022` | `755` (`rwxr-xr-x`) |
| `666` file | `077` | `600` (`rw-------`) |
| `666` file | `002` | `664` (`rw-rw-r--`) |

Predict-then-verify is the drill:

```bash
umask 027; touch predicted.txt; stat -c '%A %n' predicted.txt
-rw-r----- predicted.txt
```

`027` removes group write and all "other" bits: owner `rw`, group `r`, other none.
A `umask 000` in a login profile is a finding — every file that user creates is
world-writable. Check `umask` in `/etc/profile`, `/etc/login.defs` (`UMASK`), and
per-user dotfiles.

---

## 5. SUID, SGID and sticky — the three special bits

| Bit | Octal | Set where | Effect |
|---|---|---|---|
| SUID | `4000` | file | runs as the **file owner** (root), not the caller |
| SGID | `2000` | file | runs with the **file group** |
| SGID | `2000` | directory | new files inherit the directory's group |
| Sticky | `1000` | directory | only the file's owner (or root) can delete entries |

```bash
ls -l /usr/bin/passwd /tmp
-rwsr-xr-x 1 root root 68208 Mar 14  2024 /usr/bin/passwd
drwxrwxrwt 1 root root  4096 Dec 11 06:02 /tmp
```

`-rws------`: lowercase `s` in the owner execute position = SUID **and** executable.
Capital `S` would mean the bit is set but execute is not — usually a bug, because the
binary cannot be executed at all.

`drwxrwxrwt`: the `t` is the sticky bit. `/tmp` is world-writable, which is why any
user can create a file there; sticky is why they cannot delete everyone else's.

Find the candidates on your own box:

```bash
find /usr -xdev -type f -perm -4000 2>/dev/null
find /usr -xdev -type f -perm -2000 2>/dev/null
find /tmp /var/tmp -xdev -type f -perm -0002 2>/dev/null
```

The leading `-` in `-perm -4000` means "any of these bits set". `-perm 4000` means
"exactly those bits", which matches almost nothing. That single character is the
difference between a useful scan and a false sense of security.

Expected on a default Ubuntu server: roughly 10 SUID binaries — `passwd`, `sudo`,
`su`, `chsh`, `newgrp`, `gpasswd`, `mount`, `umount`, `chfn`, `ssh-keyscan`. A
package-managed set is normal. The finding is a SUID binary that arrived by hand, or
one whose input you can influence.

### Why SUID is the interesting bit

A SUID-root binary turns "I am a normal user" into "this specific program is root for
a moment". If that program can be made to do something other than what it was
designed for — write a file, run a command, load a library from a directory you
control — you have root.

The classic mistakes to recognize:

- a SUID binary that calls `system()` or `exec` with a user-controlled string
- a SUID binary that loads a library from the current directory (`LD_PRELOAD`,
  `LD_LIBRARY_PATH`)
- `find`/`tar`/`vim`/`less` with SUID, which can spawn shells or write files
  (`/usr/bin/find . -exec /bin/sh -p \; -quit`)
- a SUID binary in a home directory or `/tmp` (staging, not packaging)

You do not need to exploit these today — Day 06 does that deliberately. Today you
only need to be able to say, for each SUID binary: *does this need root, and can I
influence its input?*

---

## 6. ACLs, in one paragraph

Three triples cannot express "finance can read, HR cannot". That is what POSIX ACLs
are for:

```bash
getfacl /srv/finance/report.xlsx
setfacl -m u:jsmith:r-- /srv/finance/report.xlsx
setfacl -x u:jsmith /srv/finance/report.xlsx
```

`ls -l` shows a `+` after the mode when an ACL exists:
`-rw-r-----+ 1 root finance ...`. A `+` you did not expect is a finding, because the
effective access is no longer visible in the nine characters. This is also why AD
people feel at home on Linux faster than they expect: NTFS ACLs and POSIX ACLs are
the same idea with different syntax.

---

## 7. Lab: 20 minutes, read-only until step 6

Run on the lab VM (not WSL if you can avoid it — drvfs fakes modes).

**Step 1 — audit the account files**

```bash
stat -c '%A %U:%G %n' /etc/passwd /etc/shadow
awk -F: '$3 == 0 {print "uid0:", $1}' /etc/passwd
awk -F: '$3 >= 1000 && $7 !~ /nologin|false/ {print "shell:", $1, $7}' /etc/passwd
```

Expected: one `uid0: root`, and only your own account(s) with a real shell.

**Step 2 — identity and groups**

```bash
id
sudo -l
```

Write down which supplementary group grants `sudo`. That group is a privilege
boundary — Day 04 covers what happens when its membership is wrong.

**Step 3 — predict `umask`**

```bash
umask
umask 027
touch /tmp/umask-test.txt
stat -c '%A %n' /tmp/umask-test.txt
rm /tmp/umask-test.txt
```

Expected `-rw-r-----`. If you got `-rw-rw-r--`, the shell still had `022` when the
file was created — order of operations matters.

**Step 4 — build a permissions table**

```bash
mkdir -p /tmp/perms && cd /tmp/perms
touch a b c
chmod 644 a; chmod 600 b; chmod 666 c
ls -l
```

Answer from the output alone: which file can another user modify? (only `c`). Which
can they read? (`a`, `c`.)

**Step 5 — SUID inventory**

```bash
find /usr -xdev -type f -perm -4000 2>/dev/null | sort
find /usr -xdev -type f -perm -4000 2>/dev/null | wc -l
```

Save that list. Tomorrow (Day 03) you compare it against processes and sockets;
by Day 06 it becomes the privilege-escalation checklist.

**Step 6 — the only step that changes state, on your own test file**

```bash
cp /bin/true /tmp/perms/fake-suid
chmod u+s /tmp/perms/fake-suid
ls -l /tmp/perms/fake-suid
```

Expected `-rwsr-xr-x`. You now own a SUID binary that is not SUID-root (owner is
you), which is harmless — and it demonstrates that SUID's meaning depends entirely
on *who owns the file*. Clean up:

```bash
chmod u-s /tmp/perms/fake-suid && rm -rf /tmp/perms
```

**Step 7 — world-writable sweep**

```bash
find / -xdev -type f -perm -0002 2>/dev/null | head -20
```

`/tmp` and `/var/tmp` entries are expected; a world-writable file under `/etc` or
`/usr` is a finding. Do not "fix" anything yet — record it.

---

## 8. Verification: can you answer these without looking?

1. Which field in `/etc/passwd` proves root, and what value must it have?
2. Why is `/etc/shadow` `640` on Ubuntu but `000` on RHEL — and why is neither wrong?
3. If a file is `-rw------- anthony developers`, can a member of `developers` read it?
4. What does `umask 077` do to a new file, in octal?
5. What does the `t` on `/tmp` prevent?
6. Why is `-perm -4000` correct and `-perm 4000` useless for finding SUID binaries?
7. You found a SUID-root binary in `/home/anthony/bin/`. What are your next three
   questions?

If any answer needed a lookup, re-read that section before Day 03 — the next post
assumes all seven.

---

## 9. Completion checklist

- [ ] `awk` uid-0 check run; only `root` returned
- [ ] I can name the group that gives me `sudo` on the lab box
- [ ] I predicted a `027` umask result before creating the file
- [ ] I have a saved, sorted SUID list for the lab VM
- [ ] I explained (out loud) why `/tmp` needs the sticky bit
- [ ] I found zero unexpected world-writable files, or I noted the ones I found
- [ ] I cleaned up `/tmp/perms`
- [ ] I can state which single character makes the SUID scan work

---

## What's next

Day 03: processes, services and listening sockets — mapping a running process to its
binary, its user and its parent, reading systemd unit state, and justifying every
socket bound to `0.0.0.0`. It publishes Monday.

If a step here did not behave as described, that is worth writing down: distro
differences in permission defaults are exactly the kind of thing that turns a lab
into a production surprise.

{% include training-nav.html %}

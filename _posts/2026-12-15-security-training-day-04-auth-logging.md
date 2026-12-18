---
title: "Day 04 — Authentication and Logging: Prove Who Did What"
date: 2026-12-15 00:05:00 -0800
categories: [Security Training]
tags: [SecurityTraining, Week01, Linux, Logging]
day: 4
---

Day 03 showed you what is running. Today is about who tried to get in, whether they
succeeded, and whether the record can be trusted. You will read an authentication
log like a timeline, harden `sshd` without locking yourself out, recognise a
credential-guessing burst, and map the Linux evidence onto the Windows event IDs
you already know.

Index: [agentbrief.pages.dev/training](https://agentbrief.pages.dev/training/).

---

## 1. Where the evidence lives

```bash
sudo tail -n 20 /var/log/auth.log        # Debian/Ubuntu, text
journalctl -u ssh --since today --no-pager # systemd, structured
journalctl -u ssh -o verbose -n 1         # every field the journal holds
last -n 10                                # successful logins (wtmp)
sudo lastb -n 10                          # failed logins (btmp)
```

Two facts shape how you investigate:

- **journald is not a text file you can tail forever.** By default it is volatile
  (RAM) on many images: `/run/log/journal`, gone after reboot. Persistent storage is
  `/var/log/journal`, enabled by `Storage=persistent` in `journald.conf` plus a
  `mkdir -p /var/log/journal` and restart. If the directory is missing on your lab
  box, that is Finding #1 today: you are investigating a system that forgets.
- **`last`/`lastb` only show what `wtmp`/`btmp` recorded.** A fresh VM has almost
  nothing; that is not evidence of no logins, it is absence of history.

---

## 2. Reading a login attempt as a timeline

A single SSH session produces five or six lines. Learn their shape:

```
Dec 15 08:14:02 lab sshd[5120]: Accepted publickey for anthony from 192.0.2.10 port 52344 ssh2: ED25519 SHA256:...
Dec 15 08:14:02 lab sshd[5120]: pam_unix(sshd:session): session opened for user anthony(uid=1000) by (uid=0)
Dec 15 08:19:37 lab sudo: anthony : TTY=pts/0 ; PWD=/home/anthony ; USER=root ; COMMAND=/usr/bin/apt update
Dec 15 08:19:37 lab sudo: pam_unix(sudo:session): session opened for user root by anthony(uid=1000)
Dec 15 08:14:41 lab sshd[5120]: pam_unix(sshd:session): session closed for user anthony
```

Read column by column: **when · host · program[pid] · event · account · source/command**.
Then ask the four questions that turn lines into a finding:

1. **Authentication method** — `Accepted publickey` is a key; `Accepted password` is a
   secret that could be phished or reused. A password login on a host where everyone
   uses keys is worth a conversation.
2. **Source address** — expected network, or the internet? 02:00 or 14:00?
3. **Account reality** — `invalid user admin` means the name does not exist: a
   scanner. `Failed password for anthony` is a real account someone is guessing.
4. **What happened next** — a login followed by `sudo` on the same pid chain is a
   privilege event; a login followed by nothing is a dropped connection.

`pid` is the join key. `sshd[5120]` opened the session; the `pam_unix` line for
uid=1000 belongs to the same connection. Follow the pid, not the timestamp alone.

---

## 3. Bursts: from log lines to a number

```bash
sudo grep 'Failed password' /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head
```

That one-liner prints failures per source IP. What counts as a burst is a threshold
you choose and can defend: five failures from one address inside ten minutes is a
guess; five spread over a week is a user with a stale saved password on a phone.

| Pattern | Looks like | Likely cause |
|---|---|---|
| 40 failures, many `invalid user`, one IP | username sweep | internet scanner |
| 3 failures, one real account, one IP | typo or stale credential | benign |
| Failures from an internal host at night | lateral movement attempt | investigate as incident |
| `Accepted password` after 20 failures | success | treat as compromise until disproven |

The last row is the one that matters: a successful password login following a burst
is the pattern you never explain away.

Bash one-liner for a 10-minute window on one IP (no tooling needed):

```bash
sudo grep '203.0.113.45' /var/log/auth.log | grep 'Failed password' | \
  awk '{print $1,$2,$3}' | awk '{t=$3; split(t,a,":"); print ($1" "$2" "a[1]":"a[2])}' | uniq -c
```

Forty lines from `02:11` is the signal. For live defence you would add `fail2ban` or
an `nftables` rate limit; Day 14 covers the firewall half.

---

## 4. Hardening `sshd` without locking yourself out

The four directives that matter first:

| Directive | Set to | Why |
|---|---|---|
| `PermitRootLogin` | `no` (or `prohibit-password`) | root cannot be brute-forced or key-used directly |
| `PasswordAuthentication` | `no` | kills credential guessing and phishing entirely |
| `AllowUsers` / `AllowGroups` | `anthony`, `sudo` | default-deny: only named principals may log in |
| `MaxAuthTries` | `3` | shortens the guessing window |

Also worth setting on a real host: `LoginGraceTime 30`, `ClientAliveInterval 300`,
`X11Forwarding no`, `PubkeyAuthentication yes`.

**The rule that keeps you in**: never restart `sshd` with an unvalidated config, and
never do it without a second session open.

```bash
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.$(date +%F)
sudoedit /etc/ssh/sshd_config
sudo sshd -t                     # syntax + option check; silence means valid
sudo systemctl reload ssh        # reload, not restart — existing sessions survive
```

Then, **from a brand-new terminal**, open a second SSH session before closing the
first. Only after the second session works do you log out of the first. If `sshd -t`
prints anything, the config is rejected — fix it before reloading.

Rollback is literally the backup file plus a reload:

```bash
sudo cp /etc/ssh/sshd_config.bak.$(date +%F) /etc/ssh/sshd_config
sudo sshd -t && sudo systemctl reload ssh
```

Check what the daemon actually loaded, not what you think you edited:

```bash
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|allowusers|maxauthtries) '
sudo sshd -T -C user=anthony,addr=192.0.2.10,host=lab | grep -i ^permitrootlogin
```

`sshd -T` dumps the effective configuration — including defaults from
`/etc/ssh/sshd_config.d/*.conf`, which is exactly where a "my edit did nothing"
surprise comes from. On Ubuntu 24.04 the cloud images drop a file there that sets
`PasswordAuthentication yes`; order matters.

---

## 5. Windows bridge: the same evidence, different IDs

| What happened | Linux | Windows |
|---|---|---|
| Successful authentication | `Accepted publickey` / `password` | **4624** — check **Logon Type**: 2 interactive, 3 network, 10 RDP |
| Failed authentication | `Failed password` | **4625** — read **Sub Status**: `0xC0000064` user does not exist, `0xC000006A` bad password, `0xC0000234` account locked |
| Privilege use | `sudo:` line | **4672** special privileges assigned (fires for admin logons) |
| Session end | `session closed` | **4634** logoff |
| Account lockout | PAM `pam_faillock` | **4740** |

Two habits that transfer directly:

- **Logon Type changes the meaning of 4624.** A Type 3 success from a workstation is
  normal file sharing; a Type 3 success against a DC from a workstation that never
  does that is lateral movement. Linux has no such field — the source IP and the
  daemon do the same job.
- **Sub Status does the work `invalid user` does on Linux.** "Bad password" means
  the account exists and someone guessed; "user does not exist" means enumeration.

---

## 6. Log integrity is part of the control

Evidence you cannot trust is worse than no evidence, because it looks complete.

- **Persist the journal** (`Storage=persistent`) and size it (`SystemMaxUse=1G`).
  Defaults drop the oldest first; a disk-fill attack can therefore erase the attack.
- **Ship copies off the host**: rsyslog forwarding or `journalctl --vacuum`-proof
  archiving to a collector. An attacker with root deletes local logs in one command.
- **Restrict the files**: `/var/log` root-owned, auth logs 640 root:adm on Ubuntu.
  Readable logs let an intruder learn what you already noticed.
- **Watch the clock**: `timedatectl` and a working NTP client, because correlating
  the Linux log with the Windows one is impossible across skewed clocks.
- **Know the deletion tells**: a missing day in `journalctl --list-boots`, a `btmp`
  of size zero, `wtmp` timestamps out of order.

None of this is exotic. It is the difference between "I think someone guessed
passwords" and "here is the timeline, here is the source, here is what they ran".

---

## 7. Lab: 30 minutes

**Step 1 — make the journal persistent (state change, reversible)**

```bash
ls -ld /var/log/journal 2>/dev/null || echo "volatile journal: findings #1"
sudo mkdir -p /var/log/journal
sudo sed -i 's/^#\?Storage=.*/Storage=persistent/' /etc/systemd/journald.conf
sudo systemctl restart systemd-journald
journalctl --list-boots | tail -n 3
```

Expected: at least one boot listed with a real id (not only `0`).

**Step 2 — produce a real auth event and read it**

From a second terminal: `ssh localhost` (or `ssh anthony@<lab-ip>`), fail once
deliberately, then log in correctly and run `sudo true`.

```bash
sudo journalctl -u ssh --since '5 min ago' --no-pager | tail -n 12
last -n 5
```

Find: the failed attempt, the accepted line with method, the sudo line. Note the pid
that ties them together.

**Step 3 — harden `sshd`**

Back up, edit, `sshd -t`, reload, verify with `sshd -T`. Then test from a new
session that you can still log in. If you have no second machine, test with
`ssh localhost` — it still exercises the daemon.

**Step 4 — count failures by source**

Seed a few failures (`ssh baduser@localhost` three times), then run the per-IP
one-liner from section 3 and record the counts.

**Step 5 — rollback**

Restore `sshd_config` from the backup, reload, and confirm `sshd -T` shows the old
values. Keep the hardened copy as `sshd_config.hardened` for Day 05's audit.

---

## 8. Verification

1. What does `Storage=persistent` change, and which directory proves it took effect?
2. Which two sshd directives remove password guessing from the threat model entirely?
3. Why `reload` instead of `restart`, and what is the one check that must come first?
4. `Accepted password` after twenty failures — what is your next step?
5. Sub Status `0xC0000064` vs `0xC000006A` — which one means the account exists?
6. Why does a log you can delete locally still count as evidence?

---

## 9. Checklist

- [ ] Journal persisted; `--list-boots` shows history
- [ ] Found one failed and one accepted login on the lab box, with pids
- [ ] `sshd_config` backed up before editing
- [ ] `sshd -t` clean, `reload` used, second session verified
- [ ] `sshd -T` effective values recorded
- [ ] Failures-per-source count recorded
- [ ] Rollback done and verified
- [ ] I can map my own three log lines to Windows 4624 / 4625 / 4672

---

## What's next

Day 05 closes Week 1: risk scoring with a defensible number, control categories,
CIS Benchmark Level 1 as a baseline, and a one-page findings list for your own lab
VM — built from the evidence Days 01–04 produced.

{% include training-nav.html %}

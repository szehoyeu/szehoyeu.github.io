---
title: "Day 05 — Risk, Controls and Your First Mini-Audit"
date: 2026-12-16 00:05:00 -0800
categories: [Security Training]
tags: [SecurityTraining, Week01, Risk, Audit]
day: 5
---

Week 1 ends where real security work starts: turning observations into decisions
someone can act on. Today you score risk with numbers you can defend, sort controls
into categories that exist in every audit, use a published baseline instead of
inventing a checklist, and produce a one-page findings list for your own lab VM.

Index: [agentbrief.pages.dev/training](https://agentbrief.pages.dev/training/).

---

## 1. Risk, again — but this time with a register

Day 01 gave the formula. A register is that formula applied consistently:

```
risk = likelihood x impact        each 1-5, score 1-25
```

| Score | Band | Action |
|---|---|---|
| 16-25 | Critical | fix now; compensating control if you cannot |
| 10-15 | High | fix this sprint; owner and date |
| 5-9 | Medium | schedule; revisit when exposure changes |
| 1-4 | Low | accept; document why |

Two rules keep a register honest:

- **Score likelihood on exposure and capability, not on hype.** "Internet-facing and
  a public exploit exists" is a 4-5. "Isolated VLAN, no route" is a 1-2, even for a
  scary CVE.
- **The number is an argument, not a measurement.** Write one sentence per score;
  if two people score the same finding 3 apart, the sentence is what you fix.

A row is not a finding unless it names evidence: the command output that proves it.

---

## 2. Control categories: four lenses

Every control can be classified four ways. Auditors use the words; you should too.

**By intent**

| Type | Stops it happening | Example |
|---|---|---|
| Preventive | yes | `PasswordAuthentication no`, NTFS ACL, firewall rule |
| Detective | no, but tells you | `journald` + alert, 4625 monitoring, file integrity monitor |
| Corrective | after the fact | restore from backup, rebuild from image, rotate key |

Preventive controls fail open at 3 a.m.; detective controls are how you find out the
preventive one was misconfigured. A programme with only preventive controls is a
programme that does not know when it is breached.

**By mechanism**

| Type | Example |
|---|---|
| Technical | `sshd_config`, `umask`, RBAC role assignment |
| Administrative | policy, onboarding checklist, change approval |
| Physical | locked rack, badge reader, camera |

**By layer** (the same idea as the eight weeks): host, network, identity, application,
data, people.

**Compensating** — when you cannot apply the real control, you add a different one and
say so: "SMBv1 stays for a legacy app; it is reachable only from one jump host with an
allow-list and every connection is logged." That is a decision with a reason, not a
gap.

One finding can appear under several lenses. "No central auth log" is corrective
nothing, detective nothing, technical missing, so risk sits at "you will not know".

---

## 3. CIS Benchmarks: a baseline you did not invent

A benchmark turns "you should harden the box" into a numbered checklist with audit
commands and remediation text. The CIS Benchmark for Ubuntu Linux is free after a
short registration; Level 1 is "appropriate for most environments", Level 2 is
"defense in depth, may break things".

Why it matters for a Windows admin: you already accept baselines — the Microsoft
Security Baseline / Security Compliance Toolkit for Windows and AD is the same idea.
The Linux equivalent is CIS, and it gives your findings an outside reference:

> "sshd allows password auth — CIS Ubuntu 24.04 L1 §5.2.2 says no."

That sentence is what a manager approves, because it is not your opinion alone.

Do not try to implement all of Level 1 today. Use it as an audit lens: pick the ten
checks you can run read-only on the lab VM and record pass/fail.

### A ten-check read-only audit

| # | Check | Command | Pass condition |
|---|---|---|---|
| 1 | Only one uid 0 | `awk -F: '$3==0{print $1}' /etc/passwd` | `root` only |
| 2 | Shadow mode | `stat -c '%a %U:%G' /etc/shadow` | `640 root:shadow` or `000 root:root` |
| 3 | Root cannot SSH | `sudo sshd -T \| grep ^permitrootlogin` | `no` or `prohibit-password` |
| 4 | No password auth | `sudo sshd -T \| grep ^passwordauthentication` | `no` (if keys are used) |
| 5 | Journal persistent | `ls -d /var/log/journal` | exists |
| 6 | No world-writable system files | `find /etc /usr -xdev -perm -0002 2>/dev/null` | empty |
| 7 | Unexpected SUID | `find /usr -xdev -perm -4000 2>/dev/null` | package list only |
| 8 | Sudo rules reviewed | `sudo -l` | every rule justified |
| 9 | Default umask | `grep -i ^UMASK /etc/login.defs` | `022` or tighter |
| 10 | Unexpected listeners | `sudo ss -tulpn` | every 0.0.0.0 has a reason |

Ten rows, ten minutes. That is the entire skill of a first audit: reproducible
checks, written evidence, an external reference.

---

## 4. Writing the one-page finding

The format that survives a manager, a vendor call and a penetration test report:

```
FINDING  F-03  SSH accepts password authentication
RISK     High (likelihood 4, impact 4 = 16)   — internet-reachable host
EVIDENCE sudo sshd -T | grep ^passwordauthentication
         -> passwordauthentication yes
IMPACT   Any stolen password or guessable credential becomes interactive access;
         brute force and password stuffing are viable. Keys already provisioned.
FIX      sudoedit /etc/ssh/sshd_config -> PasswordAuthentication no
         sudo sshd -t && sudo systemctl reload ssh
VERIFY   sudo sshd -T | grep ^passwordauthentication -> no
         Second SSH session with key succeeds; password prompt no longer offered.
OWNER    Anthony      DUE 2026-12-19
```

Five properties make it usable: **evidence is a command and its output**, not "I
checked"; **risk is a number with a reason**; **fix is copy-pasteable**; **verify is
how you close it**; **owner and date exist**, because a finding with no owner is a
nicety.

---

## 5. Lab: 40 minutes — your Week 1 audit

Run on the lab VM. Nothing here changes state.

**Step 1 — collect**

Run all ten checks from the table above. Save the raw output to one file so the
evidence is reproducible:

```bash
{
  echo "## $(date -Is) audit on $(hostname)";
  echo "-- uid0"; awk -F: '$3==0{print $1}' /etc/passwd;
  echo "-- shadow"; stat -c '%a %U:%G' /etc/shadow;
  echo "-- sshd"; sudo sshd -T 2>/dev/null | grep -E '^(permitrootlogin|passwordauthentication|allowusers|maxauthtries) ';
  echo "-- journal"; ls -d /var/log/journal 2>&1;
  echo "-- world-writable"; find /etc /usr -xdev -perm -0002 2>/dev/null | head -5;
  echo "-- suid"; find /usr -xdev -perm -4000 2>/dev/null | sort;
  echo "-- listeners"; sudo ss -tulpnH | awk '{print $1, $5, $7}';
  echo "-- umask"; grep -i ^UMASK /etc/login.defs;
} > ~/week1-audit.txt 2>&1
less ~/week1-audit.txt
```

**Step 2 — score and write three findings**

Pick the three most interesting failing checks and write each in the format above.
Keep them on one page in `07_Progress.md` or a note of your own.

**Step 3 — classify**

For each of your three findings, write the control type that would fix it
(preventive/detective/corrective) and its mechanism. One sentence each.

**Step 4 — the exposure question**

For any finding that involves a listener or a service, write one line answering:
*does the risk change if this host is not reachable from the corporate network?*
If the answer is "risk drops by 2 likelihood", say that. It is the same insight as
the SMBv1 example in Day 01, applied to your own box.

---

## 6. Verification

1. Risk 20 vs risk 8 on the same vulnerability — what differs, and how do you prove it?
2. Name one preventive control, one detective control, and one corrective control on
   the lab box you have been building.
3. Why is "CIS L1" a better sentence in a report than "best practice"?
4. What makes a finding verifiable rather than an opinion?
5. Write the verify line for "world-writable file in /etc".
6. Your register has a risk-6 item with no owner. What is wrong with it?

---

## 7. Checklist

- [ ] Ten checks run, raw output saved to `week1-audit.txt`
- [ ] Three findings written in the five-field format
- [ ] Each finding has a risk score with a one-sentence justification
- [ ] Each finding names a control type and mechanism
- [ ] Each finding has a verify command and expected output
- [ ] The exposure question answered for any service finding
- [ ] `sshd_config.hardened` from Day 04 either applied or scheduled

---

## Week 1 is complete

You can now name the promises a control protects, score risk from exposure,
separate authentication from authorization, read and change Linux permissions
deliberately, map what is running and what is listening, read an authentication log
as a timeline, harden a daemon without locking yourself out, and write a finding
someone can act on.

Week 2 starts tomorrow: shell expansion and quoting — the rules that turn a safe
script into a root-owned remote shell, and how to avoid writing one.

{% include training-nav.html %}

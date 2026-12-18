---
title: "Day 07 — Bash Scripting Another Admin Would Trust"
date: 2026-12-18 00:05:00 -0800
categories: [Security Training]
tags: [SecurityTraining, Week02, Linux, Scripting]
day: 7
---

Day 06 gave you rules. Today you use them to write a script you would hand a
colleague without a warning: exits when something fails, validates what it was given,
cleans up after itself, and defaults to reading rather than changing.

Index: [agentbrief.pages.dev/training](https://agentbrief.pages.dev/training/).

---

## 1. The skeleton

Every script that will be run more than once starts the same way.

```bash
#!/usr/bin/env bash
# svc-audit.sh - read-only service inventory for the training lab.
# Usage: ./svc-audit.sh [-o OUTPUT] [--help]

set -euo pipefail
IFS=$'\n\t'
```

What each line buys you:

| Line | Effect |
|---|---|
| `#!/usr/bin/env bash` | runs bash from PATH, not a hardcoded path; avoids dash surprises |
| `set -e` | a failing command stops the script instead of letting it continue on garbage |
| `set -u` | unset variables are an error, not an empty string |
| `set -o pipefail` | a pipeline fails if **any** stage fails, not only the last |
| `IFS=$'\n\t'` | split only on newline/tab; spaces in paths stop silently becoming fields |

`set -e` has known blind spots: commands in `if`/`while` conditions and commands
followed by `|| true` do not trigger it. That is deliberate — you write `if command;
then …` for expected failure. What you must not do is rely on `-e` to notice failure
inside a pipeline without `pipefail`.

---

## 2. Inputs, errors and exit codes

```bash
usage() {
  cat <<'EOF'
Usage: svc-audit.sh [-o OUTPUT_FILE] [--no-suid]
  -o FILE      write the report to FILE instead of stdout
  --no-suid    skip the SUID scan (it is the slow part)
  -h, --help   show this help
EOF
}

die() { printf 'error: %s\n' "$*" >&2; exit 1; }
```

Three conventions worth keeping:

- **Errors go to stderr** (`>&2`), data to stdout. That way `script > report.txt`
  still shows the human the error.
- **Exit codes mean something**: `0` success, `1` runtime failure, `2` usage error.
  A script that always exits 0 cannot be used in a pipeline or a cron check.
- **`--help` is not optional.** It is how the next person learns the options, and it
  forces you to name them.

Parse with a `while` loop over `"$@"`, not `$*`, and quote the variable:

```bash
out=""
do_suid=1
while (($#)); do
  case "$1" in
    -o) [[ $# -ge 2 ]] || die "-o needs a file"; out="$2"; shift 2 ;;
    --no-suid) do_suid=0; shift ;;
    -h|--help) usage; exit 0 ;;
    --) shift; break ;;
    -*) usage >&2; exit 2 ;;
    *) die "unexpected argument: $1" ;;
  esac
done
```

---

## 3. Cleanup, temp files, and the trap

```bash
tmp="$(mktemp -d)"
trap 'rm -rf -- "$tmp"' EXIT
```

`mktemp -d` makes a private directory (mode 700) with a random name; a fixed name in
`/tmp` is predictable and world-writable. The `trap … EXIT` line runs cleanup
whether the script succeeds, fails or is interrupted — including on `set -e` exits.
For scripts that create config backups, add `INT TERM` to the trap list.

Do not build paths by hand in `/tmp`; do not use `$$` as a unique id (predictable,
reused).

---

## 4. Dry-run by default for anything that changes state

The read-only lab scripts in Days 01–05 did not need the pattern. The moment a script
writes, the default should be to show the plan.

```bash
apply=0
[[ "${APPLY:-0}" == "1" ]] && apply=1

run() {
  if (( apply )); then
    "$@"
  else
    printf '[dry-run] %q ' "$@"; printf '\n'
  fi
}
# run chmod 640 "$file"
```

`%q` quotes each argument for the screen so the operator sees the exact argv, spaces
and all. Requiring an explicit opt-in (`--apply` or `APPLY=1`) is a speed bump that
only costs you when you are slow enough to be dangerous.

---

## 5. Reading a script before running it

Before executing a downloaded script, look at five things:

```bash
head -n 20 script.sh                 # shebang and preamble
grep -nE 'curl|wget|eval|base64|nc |/dev/tcp' script.sh
grep -nE 'rm -rf|chmod|chown|dd |mkfs|> /etc' script.sh
grep -nE 'sudo|su ' script.sh        # does it need root? why?
wc -l script.sh                      # size vs. claimed purpose
```

Curled-and-piped installers deserve particular suspicion: they run whatever the server
sends today, with your privileges, and the version you reviewed is not the version
you run. Prefer a pinned release with a signature or hash check.

---

## 6. Lab: 30 minutes — write `svc-audit.sh`

Create `~/lab07/svc-audit.sh` (read-only — no writes except an optional report file):

1. Shebang, `set -euo pipefail`, `IFS=$'\n\t'`.
2. `usage`/`--help`, `-o FILE`, `--no-suid`, unknown arguments exit 2.
3. `mktemp -d` + `trap` cleanup.
4. Collect, one section each, to the report:
   - identity: `id -un`, `uname -srm`
   - listeners: `ss -tulpnH` (or `ss -tulnH` if not root)
   - SUID count and first five paths unless `--no-suid`
   - sshd effective settings if the binary exists: `sshd -T` filtered, or the word
     "sshd not installed"
5. Write either to stdout or `-o` file; print a final `wrote <path>` only when writing.
6. Print `--help` text when given no arguments too — a script with no arguments should
   tell the operator what to pass, not guess.

Test it three ways:

```bash
chmod 700 ~/lab07/svc-audit.sh
~/lab07/svc-audit.sh --help
~/lab07/svc-audit.sh -o /tmp/report.txt; head -n 20 /tmp/report.txt
~/lab07/svc-audit.sh --nonsense; echo "exit=$?"       # expect 2
```

If `shellcheck` is installed, run it and fix every SC2086 (unquoted) and SC2046
(word-split command substitution) it reports.

---

## 7. Verification

1. What does `pipefail` change about `cmd1 | cmd2`?
2. Why split `IFS` to newline/tab instead of leaving it default?
3. Where do errors go, and which exit code would a cron wrapper expect for "bad usage"?
4. Why does `mktemp -d` beat `mkdir /tmp/myapp`?
5. What does `trap '…' EXIT` run on, and what does it not catch unless you list signals?

---

## 8. Checklist

- [ ] Script has shebang, `set -euo pipefail`, `IFS`
- [ ] `--help` works and is short
- [ ] Unknown flag exits 2; missing `-o` argument handled with a message
- [ ] `mktemp -d` used and `trap` removes it
- [ ] Script writes nothing except the optional `-o` report
- [ ] Ran `--help`, a real report, and a bad flag
- [ ] `shellcheck` clean (or noted as unavailable)
- [ ] I read the script line by line *before* running it

---

## What's next

Day 08 moves outward a layer: packages, repositories and supply-chain trust —
how updates become root, whether a package you installed matches the one the
repository shipped, and where `curl | bash` and npm/pip installs sit on the same
spectrum. Bring your lab VM's `apt` sources.

{% include training-nav.html %}

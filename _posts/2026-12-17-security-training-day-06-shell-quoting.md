---
title: "Day 06 — Shell Expansion, Quoting and the Rules That Bite"
date: 2026-12-17 00:05:00 -0800
categories: [Security Training]
tags: [SecurityTraining, Week02, Linux, Shell]
day: 6
---

Week 2 begins. Week 1 taught you to read a running Linux system; now you learn to
write commands and scripts that do exactly one thing — not what a filename, a space,
or an attacker's argument makes them do instead.

Most "the script deleted the wrong directory" stories are not Linux bugs. They are
one unquoted variable. Today you learn the expansion model well enough to see the
bug before it runs.

Index: [agentbrief.pages.dev/training](https://agentbrief.pages.dev/training/).

---

## 1. What the shell does before the program ever runs

When bash reads a line, it expands it in a fixed order. Only after expansion does
the first word become the program and the rest its arguments.

```
tilde  →  parameter/variable  →  command substitution  →  arithmetic
       →  word splitting  →  pathname expansion (globs)  →  quote removal
```

The two steps that cause almost every incident are **word splitting** and
**globbing**. They happen *after* variable expansion and *unless* the expansion was
quoted.

```bash
name="my report.txt"
touch $name
ls -l
```

Creates two files: `my` and `report.txt`. Because the unquoted `$name` contained a
space, the shell split it into two words. Now quote it:

```bash
rm -- my report.txt 2>/dev/null
touch "$name"
ls -l
```

One file. That is the entire lesson in miniature.

---

## 2. Quoting: three levels

| Form | Variable expansion | Command substitution | Backslash in quotes | Word splitting |
|---|---|---|---|---|
| `'single'` | no | no | literal | no |
| `"double"` | yes | yes | escapes `$ ` `` ` `` `"` `\` | no |
| `$'ansi'` | no | no | yes (`\n`, `\t`, `\x41`) | no |
| unquoted | yes | yes | yes | **yes** |

Rules worth memorising:

- **Quote every expansion you did not deliberately split**: `"$var"`, `"$(cmd)"`.
- **Single quotes cannot contain a single quote**; use `'it'\''s'` or `$'it\'s'`.
- **Globs are expanded unquoted only**: `rm -- *.log` deletes matching files;
  `rm -- "*.log"` looks for a file literally named `*.log`.
- **`--` ends options.** A filename starting with `-` is otherwise parsed as a flag.
  `rm -f -rf` is an instruction to `rm`, not a file name.

---

## 3. The dangerous expansions

### Unset or empty variables

```bash
TMPDIR=""                    # e.g. a variable that failed to load
rm -rf "$TMPDIR/../cache"
```

Quoting protects spaces, not emptiness. `set -u` (error on unexpanded variable) stops
the unset case; an empty-string case needs `${TMPDIR:?}`:

```bash
set -u
: "${TMPDIR:?TMPDIR must not be empty}"
rm -rf "${TMPDIR:?}/cache"
```

`${var:?message}` aborts the shell with `message` if `var` is unset **or empty** —
the standard guard for any path that feeds `rm -rf`, `chown -R` or `find … -delete`.

### Filenames as arguments

A directory can contain a file literally named `--reference=/etc/shadow`, a space,
a newline, or a `*`. Any script that loops over filenames with `for f in $(ls)` will
split on spaces and let a name starting with `-` become an option.

Three safe idioms:

```bash
for f in ./*; do              # glob, sorted, one element per path
  echo "file: $f"
done

find . -name '*.log' -print0 | xargs -0 rm -f --     # NUL-delimited

find . -name '*.log' -exec rm -f -- {} +             # no pipeline at all
```

`./*` looks odd, but the leading `./` means every expanded name starts with `.` or
`/`, never `-`, so it can never be read as an option. `xargs -0` and `-print0`
handle spaces and newlines in names. `find -delete` is the shortest safe form when
you control the predicate.

### `eval`, `sh -c`, `$(…)` inside strings

Anything that re-parses a string re-introduces all of this against data you did not
write:

```bash
# Bad: $user comes from a list or a prompt; `; rm -rf /` is just a semicolon.
eval "useradd $user"
# Good: pass arguments as arguments.
useradd -- "$user"
```

The same principle applies in `curl "$url" | bash`: the URL's content runs with your
privileges. Piping a hash-verified file is a different risk class from piping a
moving `main` branch.

---

## 4. Parameters, ranges, and the rest of the syntax you will actually use

```bash
name="anthony"; echo "${name}_admin"        # braces: ${name}_ is unambiguous
echo "${name:-fallback}"                    # default if unset/empty
echo "${name:?must be set}"                 # abort if unset/empty
${#name}                                    # length
${path#*/}   ${path%/*}                     # strip shortest prefix/suffix
${name,,}    ${name^^}                      # lower/upper case
```

Arithmetic is `$(( ))`, and it only does integer maths:

```bash
count=$((count + 1))
```

Test/conditional syntax runs the command `[` or `[[`; `[[ ... ]]` is bash-only and
safer (no word splitting inside it):

```bash
if [[ -f "$file" && -r "$file" ]]; then echo okay; fi
if [[ "$mode" == "prod" ]]; then echo "not running this"; exit 1; fi
```

Habit: `[[ ]]` and always quote the variables inside it anyway — a habit that costs
nothing and survives being copied into a script that uses `[`.

---

## 5. The five rules

1. **Quote every expansion** — `"$x"`, `"$(cmd)"`, `"${arr[@]}"`.
2. **End options with `--`** before any user-controlled or file-derived path.
3. **`set -u` and `${var:?}`** on any path or destination that feeds a destructive command.
4. **Never parse `ls`**; iterate globs, or use `find -print0` / `-exec {} +`.
5. **Never `eval`** data; pass arguments as arguments.

---

## 6. Lab: 20 minutes

All in a scratch directory; nothing touches anything outside it.

**Step 1 — feel word splitting**

```bash
mkdir -p ~/lab06 && cd ~/lab06
name="two words.txt"
touch $name; ls -l
```

Expect two files: `two` and `words.txt`. Remove them and create with quotes:

```bash
rm -- two words.txt
touch "$name"; ls -l
```

Expect one file. Write a one-line explanation of which expansion step split it.

**Step 2 — a filename that looks like an option**

```bash
touch -- "-rf dangerous"
ls -l
rm -rf dangerous
```

`rm` treats `-rf` as a flag and `dangerous` as a file, so it does not complain about
the harmless name. Now do it correctly:

```bash
ls -- "-rf dangerous"
rm -- "-rf dangerous"
```

That is why every production script passes `--`. Write the failure down in your own
words — an instruction line in a script is just text until the filesystem chooses a
filename.

**Step 3 — the empty-variable guard**

```bash
set -u
TMPDIR=""
rm -rf "$TMPDIR/../cache"          # do not run without the guard
: "${TMPDIR:?TMPDIR must not be empty}"
```

Observe the abort message. Explain why quoting alone would not have prevented this.

**Step 4 — safe iteration**

```bash
for f in ./*; do printf 'item: %s\n' "$f"; done
find . -name '*.log' -exec echo rm -f -- {} +
```

The second command prints what it would do; it does not delete anything.

**Step 5 — `shellcheck` (optional)**

```bash
command -v shellcheck && shellcheck --severity=warning - <<'EOF'
#!/bin/bash
for f in $(ls); do rm -f $f; done
EOF
```

It flags SC2045 (iterating `ls`) and SC2086 (unquoted variable). That is today's
lesson as a tool.

---

## 7. Verification

1. Which two expansion steps happen after variable expansion, and what suppresses them?
2. Write a command that deletes every `.log` in the current directory safely, including
   a file named `my report.log` and one named `-f.log`.
3. What does `${DIR:?missing}` do that `"$DIR"` does not?
4. Why is `for f in $(ls)` unsafe while `for f in ./*` is safe?
5. What does `eval "cmd $x"` re-enable that `cmd -- "$x"` does not?

---

## 8. Checklist

- [ ] Created the two-file splitting example and the one-file fixed version
- [ ] Handled a file named `-rf dangerous` with `--` and can explain the failure
- [ ] Used `${var:?}` and saw it abort
- [ ] Ran the safe glob loop; the `find -exec echo` dry-run printed without deleting
- [ ] `shellcheck` (or its absence) noted
- [ ] I can state all five rules from memory

---

## What's next

Day 07 turns the rules into a script you would hand to another admin: shebang,
`set -euo pipefail`, `trap`, input validation, dry-run mode, exit codes, and a
read-only `svc-audit.sh` built from the commands you already ran in Days 01–05.

{% include training-nav.html %}

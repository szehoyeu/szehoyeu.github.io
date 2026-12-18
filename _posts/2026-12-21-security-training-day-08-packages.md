---
title: "Day 08 — Packages, Repositories and Supply-Chain Trust"
date: 2026-12-21 00:05:00 -0800
categories: [Security Training]
tags: [SecurityTraining, Week02, Linux, SupplyChain]
day: 8
---

Every install you run as root is a trust decision about someone else's code. Today
you look at how that decision is actually made on Linux, how a repository key is
verified, how to check whether a package on disk still matches the one the
repository shipped — and how the same questions apply to `npm`, `pip` and `curl |
bash`.

Index: [agentbrief.pages.dev/training](https://agentbrief.pages.dev/training/).

---

## 1. How an install becomes root

On Ubuntu, `apt install` does roughly this: read the repository list, fetch an
`InRelease` file signed by the repository's key, verify every `Packages` entry
against that signed index, download the `.deb`, check its hash against the one in the
signed index, then run its `preinst`/`postinst` scripts as root.

The chain is only as strong as its weakest link, and the weak links are usually:

| Link | Failure mode | What you check |
|---|---|---|
| Repository list | an extra repo added by a third-party installer | `ls /etc/apt/sources.list.d/` |
| Signing key | key trusted for "any package" or pasted from a web page | `signed-by=` is per-repo and scoped |
| TLS / mirror | a `http://` repo without a signature | `https://` or a signed index |
| `.deb` on disk | modified after install | `dpkg -V` |
| postinst script | runs as root at install time | read it before installing from a PPA |

### Sources on Ubuntu 24.04

```bash
ls /etc/apt/sources.list.d/
cat /etc/apt/sources.list.d/ubuntu.sources
```

The 24.04 format (deb822) is a small block per repo:

```
Types: deb
URIs: http://archive.ubuntu.com/ubuntu
Suites: noble noble-updates noble-security
Components: main universe restricted multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
```

`Signed-By:` points at a keyring path — that is the modern, per-repo scoping that
replaced the global `apt-key` store (`apt-key` is removed in 24.04; a key added
globally can sign *any* package on the system).

Third-party installers commonly drop a `.list`/`.sources` plus a key into
`/etc/apt/keyrings/`. Read both files before trusting them: what URL, what suite,
what key, and was the key downloaded over HTTPS from the vendor or pasted from a
blog post.

```bash
# inspect the fingerprint of a vendor key you were given
gpg --show-keys --fingerprint /etc/apt/keyrings/vendor.gpg
```

---

## 2. Updates: what is pending, and what is security-only

```bash
apt list --upgradable 2>/dev/null
apt list --upgradable 2>/dev/null | grep -i security
apt-get -s upgrade                 # simulate; prints what would change
```

`apt-get -s` (or `-s dist-upgrade`) is the read-only way to see an upgrade before
running it. On Ubuntu, `unattended-upgrades` applies security updates by default:

```bash
systemctl status unattended-upgrades --no-pager
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Two questions for an audit: is automatic security updating on, and do upgrades
require a reboot to take effect (`/var/run/reboot-required`)?

---

## 3. Did the package on disk change?

DPMS records a checksum for every file a package installed (in
`/var/lib/dpkg/info/*.md5sums`). `dpkg -V` (also `debsums` on Debian/Ubuntu) compares
disk against that record:

```bash
sudo dpkg -V                    # silent = all files match; prints modified paths
sudo dpkg -V openssh-server     # restrict to one package (also runs its postinst)
```

Output format is the `md5sum --check` characters followed by the path: `5` means the
checksum changed, `?` means it could not be read. On a healthy host `dpkg -V`
usually returns nothing or a couple of configuration-adjacent files. A modified
binary under `/usr/sbin` is a serious finding — it is the file-based way an
intruder replaces `ps`, `ssh` or `netstat`.

`dpkg -V` covers **files**, not running processes: the process you listed in Day 03
could still be running the old (deleted) binary. `ls -l /proc/<pid>/exe` showing
`(deleted)` after a package upgrade is normal; showing it when no upgrade happened
is not.

RHEL-family equivalent: `rpm -Va` (Verify All) — same idea, different letters.

---

## 4. The rest of the supply chain is the same problem

Language ecosystems ship code without a distro verifying it:

| Ecosystem | What pins it | What you check |
|---|---|---|
| npm | `package-lock.json` `integrity` (sha512 of the tarball) | `npm ci` (not `npm install`), `npm audit --omit=dev` |
| pip | `--require-hashes` with a `requirements.txt` | `pip install --require-hashes -r requirements.txt` |
| Go | `go.sum` checksums | built-in |
| Container | image digest (`@sha256:…`) | tag + digest, scan base images |
| `curl \| bash` | nothing | hash or signature of the downloaded file |

Three rules that cover most incidents:

1. **Lockfiles in version control, installs that enforce them.** `npm ci` fails if the
   lockfile and `package.json` disagree; `npm install` silently rewrites the lock.
2. **Typosquatting is the common attack, not a zero-day.** `reqeusts`, `colourama`,
   `event-stream` — names one keystroke from a real package, or a hijacked maintainer
   account publishing a malicious version. Check the maintainer and the release date
   before adding a new dependency.
3. **`curl | bash` is running an unreviewed script as you.** Prefer a signed release
   with a published checksum; if you must pipe, at least fetch first, read it
   (`less`), then run.

```bash
# pip: require hashes so a changed artifact fails closed
python3 -m pip install --require-hashes -r requirements.txt

# a downloaded installer: verify before running
sha256sum -c installer.tar.gz.sha256
gpg --verify installer.tar.gz.asc installer.tar.gz
```

---

## 5. Lab: 25 minutes — read-only on the lab VM

**Step 1 — what repositories are configured**

```bash
ls -l /etc/apt/sources.list.d/
grep -RE '^(URIs|Suites|Components|Signed-By|deb )' /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
```

Write a table: repo → URL → signed by (file path). Flag any `http://` archive
without a `Signed-By`, and any `.list` line whose key is in
`/etc/apt/trusted.gpg.d/` rather than a per-repo keyring.

**Step 2 — pending updates, security only**

```bash
apt list --upgradable 2>/dev/null | tee /tmp/upgradable.txt | wc -l
grep -i security /tmp/upgradable.txt
```

**Step 3 — integrity**

```bash
sudo dpkg -V 2>/dev/null | head -n 20
sudo dpkg -V openssh-server 2>/dev/null || true
```

Most hosts print nothing or a handful of config notes. Record the actual output rather
than the expectation — "nothing" is evidence, but only if you observed it.

**Step 4 — key fingerprints you depend on**

```bash
gpg --show-keys --fingerprint /etc/apt/keyrings/*.gpg 2>/dev/null | head -n 40
```

For the Ubuntu archive key listed in `ubuntu.sources`, look up the fingerprint in the
Ubuntu project documentation and confirm it matches. That is the one time you have to
trust a source other than the box; doing it once sets the habit.

**Step 5 — a hostile filename check on your own scratch dir**

```bash
mkdir -p ~/lab08 && cd ~/lab08
printf 'not a package\n' > "-evil.tgz"
tar czf bundle.tgz -- "-evil.tgz"
tar tzf bundle.tgz
```

A tarball can carry a member named `../x` and extract above the target directory.
`safe-extract` is not a command: use `tar --no-absolute-names` and check `tar tzf`
before extracting anything from an untrusted source. Record the member list.

---

## 6. Verification

1. What does `Signed-By=` in a `.sources` file change compared with the old global
   `apt-key` store?
2. Which file records the checksums `dpkg -V` compares against, and what does a `5`
   in the output mean?
3. Why is `npm ci` preferable to `npm install` on a server?
4. What must you do before running a `curl … | bash` installer — and what is the
   strongest alternative?
5. `dpkg -V` is silent and `/proc/1/exe` points to a deleted binary. Is that normal?
6. Name two ways a tarball can hurt you before any file is extracted.

---

## 7. Checklist

- [ ] Repository table written: URL, suite, keyring, any `http://`
- [ ] Pending security updates counted
- [ ] `dpkg -V` output captured (empty is fine — say so)
- [ ] Ubuntu archive key fingerprint looked up and compared
- [ ] `tar tzf` run on a self-made archive; `--no-absolute-names` noted
- [ ] Can explain in one sentence why `npm ci` and `--require-hashes` exist
- [ ] Shell history checked for any `curl | bash` in the last week (`history | grep -E 'curl|wget'`)

---

## What's next

Week 2 continues with Day 09: storage, mounts and `/etc/fstab` — what `noexec`, `nodev`
and `nosuid` actually stop, how to read `findmnt`, and why a full disk is a security
event. Bring a VM you are willing to add a loopback mount to.

{% include training-nav.html %}

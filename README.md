# Darkly

> 42 School — **Darkly** (web security project, subject v6.0).
> An introduction to cyber security in the field of the Web: auditing a deliberately
> vulnerable website, recovering its hidden flags, and clearly explaining every weakness.

---

## 📖 About the project

Darkly is a sealed web application (a VirtualBox `.ova` appliance) that **demonstrates real
web vulnerabilities** — many of which still show up on production websites today. The job is
to act as a security auditor: find the weaknesses, exploit them to recover proof-of-work
**flags**, and above all **explain** how each breach works, what its impact is, and how it
could have been fixed.

- The platform hides **19 vulnerabilities** and **10 flags** in total.
- A **flag** is a token of the form `FLAG{...}` that can only be read once you have actually
  exploited the breach protecting it — your proof that the exploit really works.
- The target is the web app only. Attacking the VM, the OS, or the `.ova` file itself is out
  of scope — "the whole point of Darkly is to exploit the web site."

**Target application:** FastAPI + PocketBase, served at **`http://localhost:4942`**
(VirtualBox NAT; the appliance prints the URL on its sealed console on boot).

---

## 🎯 What the subject asks for

### Mandatory part
- Perform **basic reconnaissance** to map the attack surface.
- Recover **6 flags**: **4** are won by escalating privileges *inside the web app*, step by
  step, until you become its **administrator**; the other **2** are your choice among the
  remaining weaknesses.
- Find and clearly explain **10 different vulnerabilities** (including the 6 flag breaches):
  how each works, its impact, and how it could have been avoided.
- Every vulnerability is demonstrated the same way: **a script that reproduces the
  exploitation** + a **written explanation**. Some breaches yield a flag, some do not.
- Provide a single **combined walkthrough** of the whole audit.

### Bonus part
- Recover **4 additional flags** (**10 total**) and explain **5 more vulnerabilities** (the 4
  breaches behind those flags, plus one extra weakness that exposes no flag) — i.e.
  **15 vulnerabilities** in total.
- ⚠️ The bonus is only assessed **if the mandatory part is perfect**.

### Rules
- Scripts must be **your own** — no turn-key tools such as `sqlmap`.
- The repository must **not contain any binaries**.
- You must be able to **explain everything** in the repo during the evaluation.

---

## 📂 Repository layout

One folder per breach, named after it. Each contains the exploit script, the written
explanation, a `Resources/` folder (screenshots and any payloads), and a `flag` file when the
breach yields one.

```
.
├── walkthrough.md          # combined walkthrough of the whole audit (start here)
├── README.md               # this file
├── en.subject.pdf          # the project subject
└── <N>-<breach-name>/
    ├── exploit.sh          # our own reproduction script (no sqlmap)
    ├── explanation.md      # how it works · impact · remediation
    ├── flag                # FLAG{...}  (only for flag-bearing breaches)
    └── Resources/          # screenshots / payloads
```

---

## 🧩 Vulnerabilities & flags

**10 / 10 flags · 15 / 15 vulnerabilities explained.**

### Flag-bearing breaches

| # | Breach | Vulnerability | Flag |
|---|--------|---------------|------|
| 01 | [`1-broken-access-control`](1-broken-access-control/) | Broken Access Control / IDOR | ✅ |
| 02 | [`2-unverified-email-reset-password`](2-unverified-email-reset-password/) | Unverified password reset (MD5 token) → account takeover | ✅ |
| 03 | [`3-unrestricted-file-upload`](3-unrestricted-file-upload/) | Unrestricted file upload (avatar) | ✅ |
| 04 | [`4-stored-xss`](4-stored-xss/) | Stored XSS (forum comment) | ✅ |
| 05 | [`5-csrf-origin-validation`](5-csrf-origin-validation/) | CSRF — no Origin validation | ✅ |
| 06 | [`6-unprotected-api-endpoint`](6-unprotected-api-endpoint/) | Excessive data exposure (`/api/grades`) | ✅ |
| 07 | [`7-patch-role-privilege-escalation`](7-patch-role-privilege-escalation/) | Mass assignment (`PATCH /api/profile`) | ✅ |
| 08 | [`8-xxe-agenda-import`](8-xxe-agenda-import/) | XXE — XML external entity | ✅ |
| 09 | [`9-privilege-escalation-via-pocket-base`](9-privilege-escalation-via-pocket-base/) | Privilege escalation via exposed PocketBase admin | ✅ |
| 10 | [`10-path-traversal`](10-path-traversal/) | Path traversal / LFI | ✅ |

### No-flag weaknesses (explained only)

| # | Breach | Vulnerability |
|---|--------|---------------|
| 11 | [`11-weak-leaked-jwt-secret`](11-weak-leaked-jwt-secret/) | Weak & leaked JWT secret → forged god session |
| 12 | [`12-information-disclosure-via-verbose-http-headers`](12-information-disclosure-via-verbose-http-headers/) | Information disclosure via verbose HTTP headers |
| 13 | [`13-weak-md5-password-hints`](13-weak-md5-password-hints/) | Weak password hashing (unsalted MD5 `pw_hint`) |
| 14 | [`14-weak-credentials-no-rate-limit`](14-weak-credentials-no-rate-limit/) | Weak credentials & no brute-force protection |
| 15 | [`15-sensitive-data-schema-disclosure`](15-sensitive-data-schema-disclosure/) | Sensitive data / schema disclosure & BOLA |

> 👉 See **[`walkthrough.md`](walkthrough.md)** for the full story: the recon, the
> step-by-step privilege-escalation chain to administrator, how the breaches chain into each
> other, and the complete flag summary.

---

## ▶️ How to use this repo

Start the Darkly appliance in VirtualBox and confirm the app is reachable at
`http://localhost:4942`. Then, for any breach:

```sh
cd <breach-folder>
cat explanation.md     # read how it works, its impact, and the remediation
./exploit.sh           # reproduce the exploitation
cat flag               # read the recovered flag (flag-bearing breaches only)
```

All scripts default to `http://localhost:4942`. If you reach the appliance through a tunnel
or a different host, edit the `BASE` variable at the top of the script.

Scripts are written from scratch using plain `curl` / `bash` / `openssl` — **no automated
exploitation tools**, and the repository contains **no binaries**.

---

## ⚠️ Disclaimer

This repository is coursework for 42's Darkly project. All exploitation was performed against
the project's own sealed training appliance, on authorized test accounts. The techniques here
are for **educational and defensive** purposes only — do not use them against systems you do
not own or are not explicitly authorized to test.

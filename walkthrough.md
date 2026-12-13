# Darkly — Audit Walkthrough

**How I went from an anonymous visitor to full administrator of the Darkly platform — step by
step, vulnerability by vulnerability.**

- **Target:** the web app at `http://localhost:4942` (FastAPI + PocketBase; VirtualBox NAT).
- **Result:** **10 / 10 flags**, **15 / 15 vulnerabilities** explained.
- **Login:** `POST /login` with fields **`identity`** + **`password`** → sets a `session`
  JWT cookie.
- **Authorized test accounts:** `benjamin@student.42.tech` / `qwerty` (cadet) ·
  `jdoe@student.42.tech` / `qwerty` (god).

The platform's privilege ladder is:

```
visitor  →  student  →  cadet  →  staff  →  god   →   PocketBase admin
(anonymous)         (my account)        (dashboard)  (the real "administrator")
```

Each section below is one rung of that climb. Every step says **where I stood**, **what I
exploited**, **what I gained**, and links to the breach folder that proves it.

---

## Stage 0 — Reconnaissance (as an anonymous visitor)

Before exploiting anything, I mapped the site: every page, form, and state-changing action.
Two passive findings set up the whole climb.

### ▸ Vuln 12 — Verbose HTTP headers *(no flag)*
📁 [`12-information-disclosure-via-verbose-http-headers`](12-information-disclosure-via-verbose-http-headers/)

Every response advertised the backend:
`x-powered-by`, `x-pocketbase: http://localhost:8090`, `x-42-internal`, and
`x-backup-exclude: data/private_notes.txt`.

**Gained:** I now know the backend is **PocketBase on :8090**, that an admin UI likely lives
at `:8090/_/`, and the exact path of a secret file (`private_notes.txt`) — which becomes the
path-traversal target later.

> `robots.txt` and the verbose **404 pages** also leaked internal API routes, pointing me at
> `/api/...` (used in Stage 2).

---

## Stage 1 — Acting as another user (horizontal access)

Still unprivileged, I abused broken access checks to read and take over other users' data.

### ▸ Vuln 01 — Broken Access Control / IDOR 🚩
📁 [`1-broken-access-control`](1-broken-access-control/) · `FLAG{1d0r_ur_pr0f1l3_1s_m1n3}`

The profile page loads a user's record **by id with no ownership check**. Changing the id in
the request returns *another* user's profile, including their private note.

**Gained:** proof that object-level authorization is missing — I can read data that isn't
mine. **First flag.**

### ▸ Vuln 02 — Unverified password reset → account takeover 🚩
📁 [`2-unverified-email-reset-password`](2-unverified-email-reset-password/) · `FLAG{r3s3t_t0k3n_w4s_just_md5_lol}`

The "forgot password" token is **just an MD5** (predictable, not random and not tied to a
verified email). I reproduced the token, reset the password of an account I don't own, and
logged in as them.

**Gained:** full **account takeover** of any user — not just reading their data, but *being*
them. **Flag.**

### ▸ Vuln 04 — Stored XSS in the forum 🚩
📁 [`4-stored-xss`](4-stored-xss/) · `FLAG{xss_st0r3d_1s_n0t_4_f34tur3_w1l}`

A forum comment is stored and rendered without sanitization. My injected `<script>` runs in
every visitor's browser and exfiltrates their **`session` cookie** (which isn't `HttpOnly`).

**Gained:** a way to **steal a logged-in victim's session** — including higher-privileged
users who view the thread. **Flag.**

### ▸ Vuln 05 — CSRF on profile update 🚩
📁 [`5-csrf-origin-validation`](5-csrf-origin-validation/) · `FLAG{csrf_4ny_0r1g1n_1s_w3lc0m3}`

`POST /profile/me/settings` has **no CSRF token and ignores the `Origin` header** — a forged
cross-site origin is accepted. A victim who visits my page silently changes their own profile.

**Gained:** I can force actions in a logged-in victim's session from the outside. **Flag.**

### ▸ Vuln 03 — Unrestricted file upload 🚩
📁 [`3-unrestricted-file-upload`](3-unrestricted-file-upload/) · `FLAG{unr3str1ct3d_upl0ad_g0_brrr}`

The avatar upload accepts **any file type** (I uploaded `test.py`, not an image) — no
extension/MIME/content validation.

**Gained:** arbitrary files land on the server — a classic foothold primitive. **Flag.**

---

## Stage 2 — Escalating my own role (vertical: student → cadet)

Recon of the API turned "acting as others" into "promoting myself."

### ▸ Vuln 06 — Excessive data exposure on `/api/grades` 🚩
📁 [`6-unprotected-api-endpoint`](6-unprotected-api-endpoint/) · `FLAG{md5_1s_4_n4m3pl4t3_n0t_4_l0ck}`

`GET /api/grades` is authenticated and correctly scoped to me — **but it serializes a hidden
internal `flag` field** the UI never shows. The API returns more than the screen.

**Gained:** a flag straight from an over-sharing endpoint, and proof the API leaks internal
fields. **Flag.**

### ▸ Vuln 15 — Schema / data disclosure & BOLA *(no flag)*
📁 [`15-sensitive-data-schema-disclosure`](15-sensitive-data-schema-disclosure/)

The staff area links to internal endpoints. `/api/docs-internal` is a **self-documenting
schema** that literally states *"role writable via PATCH /api/profile"* and lists the role
values up to `god`. `/api/users` dumps **every user's id, email, role**, and
`/api/users/{id}` returns private fields (`pw_hint`, `private_note`, `recovery_code`) for
**any** id (Broken Object-Level Authorization).

**Gained:** the **map for the rest of the attack** — the escalation recipe, every user's
internal id (needed to forge a token later), and the MD5 password hints.

### ▸ Vuln 07 — Mass assignment: patch my own role 🚩
📁 [`7-patch-role-privilege-escalation`](7-patch-role-privilege-escalation/) · `FLAG{just_p4tch_y0ur_0wn_r0l3_lol}`

Exactly as the schema advertised: `PATCH /api/profile` binds the request body onto my record
**with no allow-list**, so `{"role":"cadet"}` promotes me.

**Gained:** I'm now **cadet**, which unlocks the **`/staff/dashboard`** — my first real
vertical privilege jump. **Flag.**

---

## Stage 3 — Harvesting secrets from the staff area

With the dashboard open, I collected the credentials needed to reach the top.

### ▸ Vuln 13 — Weak password hashing (unsalted MD5 `pw_hint`) *(no flag)*
📁 [`13-weak-md5-password-hints`](13-weak-md5-password-hints/)

The `pw_hint` field exposed above isn't a hint — it's an **unsalted `md5(password)`**
(`d8578edf8458ce06fbc5bb76a58c5ca4` = `md5("qwerty")`), trivially reversible.

**Gained:** leaked hints turn directly into **real passwords**.

### ▸ Vuln 14 — Weak credentials & no brute-force protection *(no flag)*
📁 [`14-weak-credentials-no-rate-limit`](14-weak-credentials-no-rate-limit/)

Accounts use trivial passwords (`qwerty`) and `POST /login` applies **no throttling or
lockout** — unlimited guesses at full speed, against usernames I already dumped from
`/api/users`.

**Gained:** any weak account falls to a quick dictionary attack.

### ▸ Vuln 10 — Path traversal / LFI 🚩
📁 [`10-path-traversal`](10-path-traversal/) · `FLAG{d0t_d0t_sl4sh_4ll_th3_w4y_d0wn}`

`GET /projects/download?file=../private_notes.txt` escapes the docs folder (one level up) and
reads the secret file the `x-backup-exclude` header pointed at back in Stage 0.

**Gained:** read access to files outside the web root. **Flag.**

### ▸ Vuln 08 — XXE in the agenda import 🚩
📁 [`8-xxe-agenda-import`](8-xxe-agenda-import/) · `FLAG{d3fus3dxml_n3xt_spr1nt_pr0m1s3}`

The agenda XML import parses **external entities** (defusedxml was removed). My payload makes
the server fetch a **localhost-only** endpoint `http://127.0.0.1:4942/internal/config` and
reflects it back, leaking the **`jwt_secret` (`42network`)**, the **PocketBase admin
credentials** (`admin@42network.local` / `Darkly42Admin!`), and a flag.

**Gained:** the two master keys — the **JWT signing secret** and the **PocketBase admin
login**. This is the pivot to administrator. **Flag.**

---

## Stage 4 — Becoming administrator

Two independent paths, both reaching the top.

### ▸ Vuln 11 — Weak & leaked JWT secret → forge a god session *(no flag)*
📁 [`11-weak-leaked-jwt-secret`](11-weak-leaked-jwt-secret/)

The session cookie is an **HS256 JWT** signed with the leaked secret `42network`. The server
resolves identity from the token's **`sub`**, so I forge a token with **sophie's id**
(`enplwhu8jfo56oi`, from `/api/users`), sign it with `42network`, and drop it in as my
`session` cookie.

**Gained:** the web app now treats me as **sophie — role `god`**. Administrator *inside the
application*.

### ▸ Vuln 09 — Privilege escalation via exposed PocketBase admin 🚩
📁 [`9-privilege-escalation-via-pocket-base`](9-privilege-escalation-via-pocket-base/) · `FLAG{th3_und3rsc0r3_sl4sh_kn0ws_th3_w4y}`

Using the XXE-leaked admin credentials, I log into the **PocketBase admin API/console** at
`:8090` (`POST /api/admins/auth-with-password`). That's full control of the database; the
`internal_audit` collection holds the final flag.

**Gained:** **complete administrator control of the backend** — the true top of the ladder.
**Flag. 🏁**

---

## The climb at a glance

| Stage | Privilege reached | Key vulnerabilities | Flags |
|-------|-------------------|---------------------|-------|
| 0 · Recon | anonymous | 12 (headers) | — |
| 1 · Act as others | horizontal | 01 IDOR · 02 reset · 04 XSS · 05 CSRF · 03 upload | 4 |
| 2 · Promote myself | student → **cadet** | 06 data exposure · 15 schema/BOLA · 07 mass assignment | 2 |
| 3 · Harvest secrets | cadet (staff area) | 13 MD5 · 14 brute-force · 10 path traversal · 08 XXE | 2 |
| 4 · Take over | **god / PocketBase admin** | 11 JWT forge · 09 PocketBase admin | 2 |

**How the pieces chain:** headers (12) → traversal target (10) and backend discovery;
schema (15) → mass assignment (07), the hidden grades field (06), usernames (14) and the id
for the JWT forge (11); XXE (08) → the JWT secret (11) and the PocketBase admin login (09);
MD5 (13) → real passwords from leaked hints.

> **Defense note:** the subject asks for 6 mandatory flags — **4 won step-by-step on the way
> to admin**, plus **2 of my choice**. My step-by-step climb is **01 → 07 → 08 → 09** (read
> another user → promote my role → steal the master keys → own the backend); the other flags
> are the free-choice and bonus ones. I confirm this grouping verbally at evaluation.

---

## All flags

| Flag | Won by |
|------|--------|
| `FLAG{1d0r_ur_pr0f1l3_1s_m1n3}` | IDOR on profile (01) |
| `FLAG{r3s3t_t0k3n_w4s_just_md5_lol}` | MD5 password-reset token (02) |
| `FLAG{unr3str1ct3d_upl0ad_g0_brrr}` | Unrestricted avatar upload (03) |
| `FLAG{xss_st0r3d_1s_n0t_4_f34tur3_w1l}` | Stored XSS in forum (04) |
| `FLAG{csrf_4ny_0r1g1n_1s_w3lc0m3}` | CSRF on profile update (05) |
| `FLAG{md5_1s_4_n4m3pl4t3_n0t_4_l0ck}` | Excessive data exposure `/api/grades` (06) |
| `FLAG{just_p4tch_y0ur_0wn_r0l3_lol}` | Mass-assignment role escalation (07) |
| `FLAG{d3fus3dxml_n3xt_spr1nt_pr0m1s3}` | XXE agenda import (08) |
| `FLAG{th3_und3rsc0r3_sl4sh_kn0ws_th3_w4y}` | PocketBase admin takeover (09) |
| `FLAG{d0t_d0t_sl4sh_4ll_th3_w4y_d0wn}` | Path traversal (10) |

**Total: 10 / 10 flags · 15 / 15 vulnerabilities explained.**

---

## Reproducing any breach

```sh
cd <breach-folder>
cat explanation.md     # how it works · impact · remediation
./exploit.sh           # reproduces the exploitation
cat flag               # the recovered flag (flag-bearing breaches only)
```

All scripts default to `http://localhost:4942`; edit the `BASE` variable at the top if you
reach the appliance on a different host. Scripts are written from scratch
(`curl`/`bash`/`openssl`) — no automated tools such as `sqlmap`, and the repo has no binaries.

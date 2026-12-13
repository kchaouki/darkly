# Weak Password Hashing — Crackable Unsalted MD5 `pw_hint`

> **No `FLAG{}` for this one** — it's a cryptographic-storage weakness. The impact is
> account takeover: any exposed `pw_hint` is an **unsalted MD5** of the user's password and
> cracks instantly.

**OWASP:** A02 Cryptographic Failures · **CWE-759** (Use of a One-Way Hash without a Salt) /
**CWE-916** (Weak Password Hash)

Each user record carries a `pw_hint` field that is the **MD5 of the account password** —
fast, unsalted, and reversible by dictionary/brute force. These hints are exposed in several
places already found (the `/staff` dashboard, the PocketBase `users` collection, the
`PATCH /api/profile` response). Once you have a hint, you have the password.

---

## Evidence: it's unsalted MD5

The `users` table shows the `pw_hint` column. Three different student accounts —
**benjamin**, **dorian**, **jdoe** — all have the **exact same hash**:

```
d8578edf8458ce06fbc5bb76a58c5ca4
```

Identical hashes for different users is the tell-tale sign of **no salt**: same password →
same digest. And that digest is trivially recognised:

```bash
$ printf 'qwerty' | md5
d8578edf8458ce06fbc5bb76a58c5ca4      # == the pw_hint
```

So `pw_hint` is literally `md5(password)`. No salt, no slow KDF — just raw MD5.

## How I cracked them

MD5 is a fast hash, so a tiny wordlist recovers the student passwords offline in
milliseconds — no interaction with the server at all:

```bash
# for each leaked hint, md5 every candidate word until one matches
d8578edf8458ce06fbc5bb76a58c5ca4  ->  qwerty     (benjamin, dorian, jdoe)
```

With the password recovered, logging in as that user is immediate — this turns any read of
the `pw_hint` column (via IDOR, the staff dashboard, the mass-assignment response, or the
PocketBase admin) into **full credential compromise**.

## Why it matters

- **MD5 is not a password hash.** It's fast and collision-broken; GPUs compute billions of
  MD5s per second, so even "strong-looking" passwords fall quickly, and common ones
  (`qwerty`, `password`) fall instantly.
- **No salt.** Identical passwords produce identical hashes, so a single crack reveals every
  account sharing that password, and precomputed rainbow tables apply directly.
- **The hints are exposed.** This field shows up in `/staff`, in the raw PocketBase `users`
  records, and in API responses — so the "hint" is effectively the password handed out in a
  thin disguise.
- **Chains with everything.** Combined with the IDOR, mass-assignment, or PocketBase
  findings that expose user records, this converts data disclosure into account takeover.

## How to fix it

- **Use a slow, salted password hash** designed for credentials: **bcrypt**, **scrypt**, or
  **Argon2id** — never MD5/SHA-1/SHA-256 for passwords.
- **Per-user random salt** (built into bcrypt/argon2) so identical passwords hash
  differently and rainbow tables don't apply.
- **Never store or expose a `pw_hint` that is derived from the password.** A password hint
  must not be reversible to the password; better still, drop password hints entirely.
- **Enforce password strength** so defaults like `qwerty` can't be set.

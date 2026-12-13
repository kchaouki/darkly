# Weak / Reused Credentials & No Brute-Force Protection

> **No `FLAG{}` for this one** — it's an authentication weakness. The impact is account
> takeover by guessing: predictable, reused passwords plus a login endpoint with no
> rate-limiting or lockout.

**OWASP:** A07 Identification & Authentication Failures · **CWE-307** (Improper Restriction
of Excessive Authentication Attempts) / **CWE-521** (Weak Password Requirements)

The platform accepts **weak, trivial passwords** (an account authenticates with `qwerty`),
and the `POST /login` endpoint applies **no throttling, lockout, CAPTCHA, or alerting** on
repeated failures. Either problem alone is bad; together they make account takeover by
guessing trivial.

---

## 1. Weak password

An account logs in with the trivial password `qwerty`:

```
benjamin@student.42.tech : qwerty
```

A `qwerty` password sits at the very top of every common-password list, so even a blind
guess works. Corroborated by the hashing finding: the account's `pw_hint` is
`d8578edf8458ce06fbc5bb76a58c5ca4` = `md5("qwerty")`, i.e. the stored hint *is* the password.

## 2. No brute-force protection

`POST /login` accepts unlimited attempts at full speed. Hammering it with wrong passwords
never triggers a slow-down, temporary lockout, CAPTCHA, or any block:

```bash
# 20 bad logins back-to-back — every one returns promptly, none is throttled/locked
for i in $(seq 1 20); do
  curl -s -o /dev/null -w "%{http_code} " "$BASE/login" \
    --data-urlencode "identity=benjamin@student.42.tech" \
    --data-urlencode "password=wrong$i"
done
# -> a wall of 200/401s, no 429, no lockout
```

With no rate limit, an attacker can run a full dictionary / credential-stuffing attack
against every known username (the user list is itself exposed via `/api/users`, the staff
dashboard, and the forum "currently online" list).

## Why it matters

- **Guessable credentials** mean a weak password (`qwerty`) falls to the first guess, and a
  password leaked from elsewhere is likely to work here too.
- **No throttling turns slow guessing into fast guessing.** Thousands of attempts per
  minute are possible, so weak passwords fall in seconds and even moderate ones fall over
  time — undetected, since nothing logs or alerts on the flood.
- **The usernames are public** (forum, `/api/users`, staff dashboard), so the attacker only
  needs the password half of the pair — exactly the half that's weakest here.

## How to fix it

- **Enforce strong passwords** at registration/reset: minimum length, block known-breached
  and common passwords (`qwerty`, `password`, …), and never ship default/shared credentials.
- **Rate-limit and lock out** failed logins: per-account and per-IP throttling, exponential
  back-off, temporary lockout after N failures, and CAPTCHA on suspicious volume.
- **Detect and alert** on credential-stuffing patterns (bursts of failures across many
  accounts); log authentication failures.
- **Add MFA**, at least for staff/`god` accounts, so a guessed password isn't sufficient on
  its own.
- Don't needlessly expose the full username list to unauthenticated or low-privilege users.

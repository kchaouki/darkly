# Sensitive Data / Schema Disclosure & BOLA (Broken Object-Level Authorization)

> **No `FLAG{}` for this one** — it's an information-disclosure weakness.

**OWASP:** A01 Broken Access Control (BOLA) / A05 Security Misconfiguration ·

---

## What it is

The staff dashboard links to internal API endpoints that leak backend information:

- a **schema/debug endpoint** that documents the platform's own weaknesses, and
- a **single-object endpoint** that returns private fields for *any* user id — Broken
  Object-Level Authorisation (BOLA).

## How the breach works

On `/staff/dashboard`, the **All users** table has `JSON ↗` and `SCHEMA ↗` links. They open
raw internal endpoints:

![Staff dashboard JSON / SCHEMA links](Resources/Screenshot-1.png)

**1) `SCHEMA ↗` → `/api/docs-internal`** — the internal schema: writable fields, the role
enum, and notes pointing at the attack sinks.

```bash
curl -s http://localhost:4942/api/docs-internal
# role is writable (values up to "god")
```

![/api/docs-internal schema](Resources/Screenshot-2.png)

**2) `JSON ↗` → `/api/users`** — the full user directory: ids, emails, and roles for everyone
(including the `god` accounts).

![/api/users directory](Resources/Screenshot-3.png)

**3) `/api/users/{id}` → BOLA** — following any id returns that user's full record, including
private fields, with no check that it's your own:

```bash
curl -s http://localhost:4942/api/users/<victim_id>
# -> private_note, pw_hint, recovery_code, hidden email ...
```

![/api/users/{id} full record](Resources/Screenshot-4.png)

## Impact

A roadmap for every other attack (mass-assignment field list, grades-flag query, usernames
for brute-force, internal ids for JWT forgery) **plus** direct disclosure of any user's
private notes and password hints.

## How it could have been avoided

- Remove internal/debug documentation endpoints (`/api/docs-internal`) from production.
- Enforce per-object authorisation on `/api/users/{id}` — return only the caller's own
  record, and never leak `pw_hint`, `private_note`, or `recovery_code`.

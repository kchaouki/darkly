# Privilege Escalation via Exposed PocketBase Admin

**Flag:** `FLAG{th3_und3rsc0r3_sl4sh_kn0ws_th3_w4y}`

The FastAPI app leaks the address of its **PocketBase** backend, whose admin console is
reachable, and the PocketBase **admin credentials** were disclosed earlier (via the XXE
`/internal/config` leak). Logging into the PocketBase admin UI grants direct, unrestricted
read/write over the whole database — every collection, every user. From there it's trivial
to escalate any account to `god` and to read internal-only records, including the audit
flag.

> This breach chains off the [XXE finding](../8-xxe-agenda-import/explanation.md), which
> leaked `pb_admin_email: admin@42network.local` and `pb_admin_password: Darkly42Admin!`.

---

## 1. The app points at its database

Every response from the app carries a header advertising the PocketBase backend:

```
x-pocketbase: http://localhost:8090
```

![x-pocketbase response header leaking the backend URL](Resources/Screenshot-1.png)

PocketBase ships an admin UI at `/_/`. Combined with the leaked admin credentials, that's a
full back-office login sitting behind the app.

## 2. Log into the PocketBase admin console

Browsing to `http://localhost:8090/_/#/login` and signing in with the leaked admin
credentials (`admin@42network.local` / `Darkly42Admin!`) succeeds:

![PocketBase admin sign-in](Resources/Screenshot-2.png)

This is **superuser access to the database**, not a scoped app account — PocketBase admins
bypass all collection API rules.

## 3. Full database access

Inside, every collection is browsable and editable: `users`, `agenda_imports`, `comments`,
`grades`, `internal_audit`, `internal_config`, `newsletter`, `posts`, `projects`. The
`users` table alone exposes every account's role, `pw_hint`, and `recovery_code` (several of
which literally contain other breaches' flags):

![PocketBase users collection — all accounts, roles, hints, recovery codes](Resources/Screenshot-3.png)

## 4. Escalate any account to `god`

Opening my own user record (`jdoe`) and editing the `role` field directly to **`god`**
(and bumping `level`) is a one-click privilege escalation — no app logic, no checks, just a
raw DB write:

![Editing jdoe's record — role set to god](Resources/Screenshot-4.png)

Back in the app, `/profile/z4p1cnx47mfy50f` now shows jdoe with the **GOD** badge, role
`god`, and the sidebar access level climbs all the way to **Staff 42** with **ADMIN**
unlocked — the DB edit is authoritative, so the app honours it immediately:

![App profile now shows jdoe as GOD after the DB edit](Resources/Screenshot-5.png)

## 5. Read the internal audit flag

With full DB read, the `internal_audit` collection — an internal-only table the app never
exposes — contains the breach flag:

> god-tier export OK — flag retained for the security audit:
> `FLAG{th3_und3rsc0r3_sl4sh_kn0ws_th3_w4y}`

![internal_audit record holding the flag](Resources/Screenshot-6.png)

---

## Why it matters

- **The database admin is reachable and its creds were leaked.** PocketBase's admin console
  is superuser-level: it ignores every collection access rule the app relies on. Once an
  attacker reaches it with valid admin creds, the application's entire security model is
  moot.
- **Total compromise.** Read/write over all collections means: escalate any user to `god`,
  edit grades, read every `pw_hint`/`recovery_code`, dump internal tables, alter or destroy
  data. This is the deepest level of compromise on the platform.
- **It's a chain.** The admin password came from the XXE config leak, which came from the
  unsafe XML parser — a reminder that one "small" disclosure cascades into full takeover.

## How to fix it

- **Never expose the PocketBase admin UI/API to clients.** Bind it to localhost only and put
  it behind the network boundary / VPN / mTLS; students should reach PocketBase only through
  the app's scoped API, never `:8090/_/` directly.
- **Don't leak the backend address.** Remove the `x-pocketbase` header (and other
  `x-*-internal` debug headers) from production responses.
- **Rotate the admin credentials now** and store them in a secrets manager — and fix the XXE
  that leaked them in the first place.
- **Harden PocketBase:** strong unique admin password + MFA, strict collection API rules, and
  make privileged fields (`role`, `level`, `verified`) non-writable except through an
  audited admin workflow.

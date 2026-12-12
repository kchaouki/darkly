# Patch Your Own Role to Escalate Privileges

**Flag:** `FLAG{just_p4tch_y0ur_0wn_r0l3_lol}`

The profile-update API (`PATCH /api/profile`) binds the incoming JSON **straight onto the
user record** without a field allowlist. A field like `role` — which should only ever be
set by staff — is writable by the user themselves. By sending `{"role":"cadet"}` an ordinary
student promotes their own account and unlocks staff-only areas.

---

## Where I found it

Logged in as the ordinary student account **jdoe@student.42.tech** (`JDOE`, Wilcity, role
**STUDENT**).

![Student home dashboard — jdoe is a STUDENT](Resources/Screenshot_1.png)

Browsing to `/staff` shows a locked Staff area that all but spells out the attack:

> Cadet access required. Try `PATCH /api/profile` with the right fields.

![Staff area hinting at PATCH /api/profile](Resources/Screenshot_2.png)

The hint names the endpoint (`/api/profile`), the method (`PATCH`) and tells us the gate is
a *field* ("the right fields") — classic mass-assignment territory: the record almost
certainly has a `role` field the server will happily overwrite.

---

## How I exploited it

In Burp Repeater I sent a `PATCH /api/profile` with my own session cookie and a JSON body
that sets the one field I'm not supposed to touch:

```
PATCH /api/profile HTTP/1.1
Host: localhost:4942
Content-Type: application/json
Cookie: session=eyJhbGci...

{"role":"cadet"}
```

The server accepted it and returned my updated user record — now with elevated role:

```json
{
  "email": "jdoe@student.42.tech",
  "id": "z4p1cnx47mfy50f",
  "name": "John Doe",
  "role": "cadet",          <-- escalated
  "username": "jdoe",
  "verified": false
}
```

![PATCH /api/profile setting role=cadet, 200 OK](Resources/Screenshot_3.png)

My profile now shows the **CADET** badge, and the sidebar access level climbs to
*Staff campus*:

![Profile now shows CADET role](Resources/Screenshot_4.png)

With the cadet role, the previously locked `/staff/dashboard` opens and hands over the
internal staff flag (along with the full user table — logins, emails, roles, password
hint hashes):

> 🔒 Cadet+ access granted — internal staff flag: `FLAG{just_p4tch_y0ur_0wn_r0l3_lol}`

![Staff dashboard unlocked, flag revealed](Resources/Screenshot_5.png)

---

## Why it matters

- **The server trusts the client with fields it must control itself.** `role` is an
  authorization field — the whole access model depends on it — yet the update endpoint lets
  the account's owner write it. One request turns a student into cadet.
- **Full privilege escalation.** Cadet+ access exposes the staff dashboard: every user's
  login, email, role and password-hint hash, the newsletter list, and internal links
  (`/api/users`, `/api/grades`, PocketBase admin `/_/`). From here the blast radius is the
  whole platform.
- **It's silent.** No approval, no staff action — the victim is the system itself.

## How to fix it

- **Allowlist writable fields.** The update handler must accept only the fields a user may
  change (`first_name`, `last_name`, `campus`, `avatar`, …) and ignore everything else.
  Never bind the raw request body onto the model (`user.update(**request.json)`).
- **Keep privileged fields server-controlled.** `role`, `verified`, `id`, `level`, `email`
  (and similar) must be settable only through a separate, staff-authorized path with its
  own authorization check — never via the self-service profile endpoint.
- **Authorize the action, not just the route.** Even if `role` were submitted, the server
  should verify the *caller* is allowed to grant that role before applying it.
- **Don't advertise the attack.** The `/staff` page literally names the vulnerable endpoint
  and field; error/help text shouldn't leak the internal API shape.

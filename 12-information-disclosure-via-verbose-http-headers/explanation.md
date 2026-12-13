# Information Disclosure via Verbose HTTP Headers

> **No `FLAG{}` for this one** — it's a low-severity misconfiguration. The impact is
> *recon*: the headers hand an attacker the stack, exact versions, the backend's address,
> internal metadata, and even a sensitive file path — each of which feeds a bigger breach.

**OWASP:** A05 Security Misconfiguration · **CWE-200** (Exposure of Sensitive Information)

Every response from the app carries debug/metadata headers that should never ship to
clients. On their own they don't grant access, but each one shortens the path to a real
compromise elsewhere in the platform.

---

## What leaks

```
x-powered-by:     Python/3.11 FastAPI/0.104      <- stack + exact versions
x-pocketbase:     http://localhost:8090           <- points at the backend DB
x-42-internal:    campus=paris                    <- internal metadata
x-backup-exclude: data/private_notes.txt          <- exact sensitive file path
```

Reproduce by dumping the response headers:

```bash
curl -s -D - -o /dev/null http://localhost:4942/
# x-powered-by: Python/3.11 FastAPI/0.104   <- stack/version disclosure
# x-pocketbase: http://localhost:8090        <- points at the backend
# x-42-internal: campus=paris                <- internal metadata

curl -s -D - -o /dev/null http://localhost:4942/backup
# x-backup-exclude: data/private_notes.txt   <- the exact LFI target (breach 09)
```

## Why each one matters

| Header | Discloses | Feeds into |
|--------|-----------|------------|
| `x-powered-by: Python/3.11 FastAPI/0.104` | The web stack and **exact version numbers** | CVE lookup / targeted exploits against known FastAPI/Python bugs |
| `x-pocketbase: http://localhost:8090` | The **PocketBase backend address** and admin console (`/_/`) | The PocketBase admin takeover (privilege escalation breach) |
| `x-42-internal: campus=paris` | Internal naming/metadata | Fingerprinting, internal conventions |
| `x-backup-exclude: data/private_notes.txt` | The **exact path** of a sensitive file deliberately kept out of backups | The path-traversal / LFI breach — it names the file to target |

The app's own source comments confirm this is unfinished cleanup, not intended behaviour:

> `<!-- TODO: remove debug headers before v1.4 release — wil -->`

## Related misconfigurations

The same "shipped the debug/insecure defaults" problem shows up in two more places that
each enable a separate breach:

- **Session cookie is not `HttpOnly`.** `document.cookie` returns the raw JWT, so any XSS
  can read and exfiltrate the session (demonstrated in the stored-XSS breach). The source
  comments even flag it: `<!-- TODO: migrate session cookie to httponly=true — ticket #4201 -->`.
- **PocketBase admin UI is reachable at `:8090/_/`.** The backend's superuser console is
  exposed on the network rather than bound to localhost-only — which, with the admin creds
  leaked via XXE, leads straight to the database/privilege-escalation takeover.

Together these are the platform's **security-misconfiguration surface**: verbose headers,
a non-HttpOnly auth cookie, and an exposed admin backend.

## Why it's a (low-severity) vulnerability

- **Security by obscurity, broken in reverse.** These headers *advertise* exactly what an
  attacker would otherwise have to guess: the tech stack to attack, where the database
  lives, and the name of a secret file. `x-backup-exclude` is the clearest example — it
  literally points at `private_notes.txt`, the file the LFI breach exfiltrates.
- **Defence in depth.** A hardened service never discloses its stack, versions, internal
  hostnames/ports, or filesystem paths. Removing them doesn't fix the deeper bugs, but it
  removes the free reconnaissance that makes those bugs easy to find and chain.
- **Severity: Low / Informational** — these are *enablers*, not exploits. No header here
  grants access by itself; they accelerate the breaches that do.

## How to fix it

- **Strip all non-essential response headers in production:** remove `x-powered-by`,
  `x-pocketbase`, `x-42-internal`, `x-backup-exclude`, and any other `x-*-internal` /
  debug headers (add them to the reverse proxy's response-header deny list).
- **Never put internal hostnames, ports, or file paths in client-visible responses** (or
  in HTML comments).
- Suppress framework version banners (disable/override `Server` and `x-powered-by`).
- **Set the session cookie `HttpOnly` (and `Secure`, `SameSite`)** so script can't read the
  JWT — closes the XSS → session-theft path.
- **Bind the PocketBase admin UI/API to localhost only** (behind the network boundary);
  never expose `:8090/_/` to clients.
- Treat header output as part of the attack surface in code review and CI.

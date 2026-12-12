# Path Traversal — Download Files Outside the Docs Folder

> Also known as **Local File Inclusion (LFI)** / **Directory Traversal** (CWE-22).
> **OWASP:** A01 Broken Access Control · A05 Security Misconfiguration

**Flag:** `FLAG{d0t_d0t_sl4sh_4ll_th3_w4y_d0wn}`

The project-docs download endpoint (`GET /projects/download?file=...`) takes a filename
from the user and joins it onto a base directory **without containing it**. By prefixing
the filename with `../`, the path climbs out of the intended docs folder and reads
neighbouring files — here an internal ops note that was never meant to be public. (A weak
filter limits how far you can climb — deeper traversal like `../../etc/passwd` is blocked —
but it doesn't stop the single-level traversal that matters — see *Why it matters*.)

---

## 1. The source hints at it

Reading the page source of `/projects`, developer comments left in production describe the
endpoint and all but admit it's unsafe:

> `dorian: /projects/download serves any file you ask for. wil: it's a feature, not a directory listing.`

![Source comment describing /projects/download](Resources/Screenshot-1.png)

"serves any file you ask for" is a path-traversal invitation: the server takes a filename
straight from the request and hands back whatever it resolves to.

## 2. Find a file worth stealing

`GET /backup` is forbidden (403), but its **response headers leak the target** — a backup
config that names an excluded file:

```
x-backup-dest:    localhost:/opt/pocketbase/pb_data
x-backup-exclude: data/private_notes.txt
```

![/backup 403 but headers leak private_notes.txt](Resources/Screenshot-2.png)

So there's a `private_notes.txt` the ops team deliberately keeps out of backups — exactly
the kind of file that shouldn't be reachable from the web.

## 3. Confirm the endpoint works normally

First, a baseline request with a legitimate filename returns the expected document:

```
GET /projects/download?file=faq_darkly.pdf   ->   200 OK, application/pdf
```

![Normal download of faq_darkly.pdf](Resources/Screenshot-3.png)

The server reads the `file` parameter and streams back the matching document. Now the only
question is whether it stops me from stepping *outside* the docs folder.

## 4. Traverse out and grab the note

It doesn't. Prefixing the filename with `../` walks up one directory and reads the private
note sitting beside the docs folder:

```
GET /projects/download?file=../private_notes.txt   ->   200 OK, text/plain
```

Response body:

```
# 42 Network — internal ops note (NOT for the public webroot) — wil
# reminder: rotate the pb_admin password after the security audit. (we won't.)
# emilie keeps saying /projects/download joins paths without sanitizing. it's fine.
recovery_flag=FLAG{d0t_d0t_sl4sh_4ll_th3_w4y_d0wn}
```

![Traversal with ../private_notes.txt returning the flag](Resources/Screenshot-4.png)

The note even confirms the root cause — *"joins paths without sanitizing"* — and leaks the
flag.

---

## Why it matters

- **Traversal outside the docs folder.** The server builds the path as roughly
  `base_dir + file` and doesn't stop `../`, so a request can climb out of the intended docs
  directory and read neighbouring files like the internal `private_notes.txt`.
- **The guard is incomplete, not absent.** Deeper traversal is rejected
  (`../../etc/passwd` → `403 {"error":"forbidden"}`), while a single `../` is served. So the
  filter limits *depth*: it allows climbing exactly one level — into the directory that
  holds `private_notes.txt` — but blocks anything further up the tree. That's enough to leak
  the internal note (and any other file sitting one level above the docs folder), even if it
  stops short of `/etc/passwd`. A depth/prefix guard like this is still the wrong control:
  the fix is proper containment, not "allow one `../`."
- **Leads to deeper compromise.** The stolen note points at the `pb_admin` password and the
  PocketBase data directory; a traversal to those files can escalate to full database/admin
  takeover.
- **Confirmed unsafe by design.** The code joins user input onto a path and trusts it; the
  comments show the team knew (*"joins paths without sanitizing… it's fine"*) and shipped
  anyway.

## How to fix it

- **Never pass user input to the filesystem directly.** Resolve the final absolute path and
  verify it stays inside the allowed base directory (e.g. `os.path.realpath()` then check it
  starts with the docs root); reject anything that escapes.
- **Allowlist, don't blocklist.** Map a request to a known set of permitted files (an id or
  enum), rather than accepting a free-form filename. Stripping `../` by hand is error-prone
  (encodings, `....//`, absolute paths) — don't rely on it.
- **Reject path separators and absolute paths** in the parameter, and canonicalize before
  the check.
- **Least privilege:** run the app with no read access to secrets, config, or the DB data
  directory, so even a traversal yields nothing sensitive.
- **Don't leak internal paths** in headers/comments (`x-backup-*`, the ops note); remove
  debug metadata from production responses.

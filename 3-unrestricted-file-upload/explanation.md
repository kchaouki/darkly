# Unrestricted File Upload — Avatar Accepts Any File

**Flag:** `FLAG{unr3str1ct3d_upl0ad_g0_brrr}`

The profile's **avatar uploader** is meant to take an image, but it does **no
validation** — not the extension, not the content type, not the file contents.
You can hand it a `.py` script (or anything else) and the server happily accepts
it. That's an unrestricted file upload: a classic path to storing malicious files
(web shells, scripts) on the server.

Here is how I found it, step by step.

---

### 1. Logged in, I head to my profile

Signed in as Benjamin (STUDENT). From Home → profile.

![Home](Resources/Screenshot-1.png)

### 2. Edit profile → Profile settings

The profile has an **Edit profile** button that opens *Profile settings*, which
includes an **Avatar → Upload image** box.

![Profile](Resources/Screenshot-2.png)

### 3. I pick a non-image file

Instead of a `.png`/`.jpg`, I select **`test.py`** — a plain Python script,
clearly not an image — and hit **Upload**.

![Choose test.py](Resources/Screenshot-3.png)

### 4. The server accepts it

The upload goes through and the page confirms it:

![Upload accepted](Resources/Screenshot-4.png)

```
Unrestricted upload accepted: FLAG{unr3str1ct3d_upl0ad_g0_brrr}
```

---

## Why it's bad

No restriction on file type, extension, or content means an attacker can upload
executable scripts, web shells, HTML (stored XSS), or oversized/malicious files.
If any uploaded file can later be served or executed by the server, this leads
straight to **remote code execution** or account/host compromise.

## Fix

- **Whitelist** allowed types by extension **and** verify real content
  (magic bytes / image decode), not just the client-sent MIME type.
- Store uploads **outside the web root**, rename them to random names, and strip
  executable permissions.
- Never serve user uploads from a path where they can be executed; serve them
  with a fixed, safe `Content-Type` and `Content-Disposition`.
- Enforce a size limit and scan/validate before saving.

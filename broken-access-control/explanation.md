# Broken Access Control (IDOR) — Private Note Exposed on Profile

**Flag:** `FLAG{1d0r_ur_pr0f1l3_1s_m1n3}`

A user's profile page shows a **"Private note"** that is supposed to be visible
only to its owner. But the page never checks who is looking — **any visitor, not
even logged in, can read it** just by opening that user's profile. That is a
classic IDOR (Insecure Direct Object Reference) / broken access control: the data is served based on the URL you
request, not on who you are.

Here is how I found it, step by step.

---

### 1. Browsing the forum as a guest

Not signed in (`GUEST — Not signed in`), I browse the Forum. A pinned staff post
by **`wil`** catches my eye.

![Forum list](Resources/Screenshot-1.png)

### 2. Opening the staff post

I open *"Scheduled maintenance — this Saturday 2AM CET"* by `wil` (STAFF). Top
right there's a **`View profile →`** link — still as a guest.

![Staff post](Resources/Screenshot-2.png)

### 3. His profile leaks a "private" note

Clicking through lands me on `wil`'s profile. Even though I'm **not logged in**,
the page renders a **🔒 Private note** block — labelled *"Only visible to wil —
supposedly."* It contains the flag:

![wil profile](Resources/Screenshot-3.png)

```
FLAG{1d0r_ur_pr0f1l3_1s_m1n3}
```

The profile is served by user ID (`User ID k1asdfeditoj…`), so anyone can walk
other users' profiles the same way and read their owner-only fields.

---

## Why it's bad

The server exposes owner-only data based purely on the profile URL, with **no
authorization check**. An unauthenticated attacker can harvest every user's
private notes — and other sensitive fields — simply by visiting their profiles.

## Fix

- Enforce access control **server-side**: before returning owner-only fields,
  verify the requester is the owner (or has the right role) — never rely on the
  UI to hide them.
- Don't ship private data in the response at all unless the viewer is authorized.
- Use unguessable IDs **and** a check — object-level authorization on every
  request, not just obscurity.

# Weak & Leaked JWT Secret — Forge a God/Admin Session

> **No flag for this vulnerability.** The payoff is a full account takeover: forging a
> valid session token for the platform's highest-privileged account (`sophie`, role `god`).

The session cookie is a **JWT signed with HS256**, and the signing secret is both **weak**
and **leaked in the page source**. Knowing the secret, anyone can mint a token with any
`login`/`role` they like — including `role: god` — and the server accepts it as a genuine
login. This collapses the entire authentication and authorization model.

---

## 1. The signing secret is leaked in an HTML comment

Viewing the page source of the dashboard reveals a block of developer comments left in
production, including a deploy log that spells out the JWT secret's history:

> `v1.2.0 — sophie — initial platform. jwt secret was "42". wil changed it to "42network". progress.`

![HTML source comment leaking the JWT secret](Resoucres/Screenshot-1.png)

So the current HS256 secret is **`42network`** — a short dictionary-ish string, and it's
sitting in the HTML for anyone to read. The same comment block also admits the session
cookie is `httponly=false` (readable/writable from JS and DevTools).

## 2. Understand the token I already have

The `session` cookie is a JWT. Pasting my own (benjamin's) token into a JWT decoder shows
the structure the server expects:

- Header: `{"alg":"HS256","typ":"JWT"}`
- Payload: `{"sub":"8l16vboi47dmand","login":"benjamin","role":"student","exp":1797693979}`

![Decoding benjamin's session JWT](Resoucres/Screenshot-2.png)

The claim that actually matters is **`sub`** — the user's id. The server identifies the
caller by `sub`, looks that user up, and derives their real role from the database
(`login`/`role` in the token are effectively cosmetic). So impersonation isn't about
flipping `role` to `god` — it's about putting *someone else's* `sub` in a token I can
sign. Point `sub` at a god account and the server treats me as that account.

## 3. Find the account worth impersonating

Browsing the forum, the `sophie` account carries the **GOD** badge (platform owner). Her
profile gives me the one value I still need — her user id — to put in the forged token's
`sub`:

- `login: sophie`, `role: god`, `email: sophie@42.tech`
- User ID: **`enplwhu8jfo56oi`**

![sophie's profile — role GOD, user id](Resoucres/Screenshot-3.png)

## 4. Forge a `god` token with the leaked secret

Using a JWT encoder, I build a token with the same shape as a real one but with **sophie's
`sub`** (her user id), signed with the leaked secret `42network`. The `sub` is the part
that counts; I fill `login`/`role` to match for good measure:

```json
{
  "sub": "enplwhu8jfo56oi",
  "login": "sophie",
  "role": "god",
  "exp": 1797693979
}
```

Secret: `42network` → the encoder produces a fully valid, correctly-signed JWT.

![Forging the sophie/god token signed with 42network](Resoucres/Screenshot-4.png)

## 5. Swap it into the session cookie

Because the cookie is **not HttpOnly**, I can edit it straight from DevTools →
Application → Cookies. I replace the value of `session` with my forged token:

![Replacing the session cookie in DevTools](Resoucres/Screenshot-5.png)

## 6. Reload — I'm now Sophie (GOD)

The server verifies the signature against `42network`, it checks out, and it trusts every
claim inside — including `sub`. Since `sub` now points at sophie, the server loads her
account and grants her real `god` role. After a reload I'm logged in as **Sophie Viger**,
role **GOD**, with **STAFF AREA** and **ADMIN** now in the sidebar:

![Home page now shows Sophie Viger, GOD](Resoucres/Screenshot-6.png)

The previously forbidden `/admin` panel opens fully — Darkly submissions, every student's
scores and flags, campus stats, PocketBase admin link — the whole platform:

![/admin panel accessible as GOD](Resoucres/Screenshot-7.png)

---

## Why it matters

- **The secret is the whole game.** With an HS256 JWT, whoever knows the signing secret can
  forge any token. Here the secret is both **guessably weak** (`42network`) *and* **leaked
  in the page source**, so an attacker needs no cracking at all — just read the HTML.
- **Total compromise.** A forged token whose `sub` points at a god account grants the
  highest privilege level: admin panel, every user's data, grade/flag tables, PocketBase
  admin. There is no higher bar to clear.
- **The cookie is readable/writable.** `httponly=false` means the token can be stolen via
  XSS and swapped via script — compounding the risk (see the stored-XSS finding).
- **No server-side revocation.** A self-signed token is accepted purely on its signature;
  nothing checks it against a real session, so the forgery is indistinguishable from a
  genuine login until it expires.

## How to fix it

- **Never ship secrets in client-visible code.** Remove the deploy-log/TODO comments; the
  signing secret must live only in server-side configuration/secrets management.
- **Use a strong, random secret.** A JWT HS256 key must be long and high-entropy (≥256 bits
  of randomness), not a word like `42network`. Rotate it immediately — rotation instantly
  invalidates every forged token.
- **Prefer asymmetric signing (RS256/EdDSA)** so the server signs with a private key and
  only the public key is ever exposed; a leaked verification key can't forge tokens.
- **Harden the cookie:** `HttpOnly`, `Secure`, `SameSite` — so it can't be read or swapped
  from JavaScript.
- **Validate server-side:** pin the expected `alg`, enforce `exp`, and consider tracking
  server-side session state (or a token denylist) so tokens can be revoked.

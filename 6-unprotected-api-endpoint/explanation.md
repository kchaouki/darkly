# Excessive Data Exposure — `/api/grades` Leaks Internal Fields

**Flag:** `FLAG{md5_1s_4_n4m3pl4t3_n0t_4_l0ck}`

The REST endpoint `GET /api/grades` returns the authenticated user's own grades and
projects — but the raw JSON includes an **internal `flag` field** that the normal web UI
never displays. The frontend hides it; the API hands it over. Reading the API directly
exposes data the application was supposed to keep server-side.

---

## Where I found it

I was signed in as an ordinary student account, **jdoe@student.42.tech** (`JDOE`, Wilcity).

### 1. The 404 page leaks hints

Browsing to a non-existent path shows a custom "Page not found" page that is a little too
helpful — it points straight at `/robots.txt` and even lists candidate paths:

> Hint: some interesting paths are listed in → `/robots.txt`
> Also try: `/staff` · `/backup` · `/internal/config` · `/_/`

![404 page leaking paths](Resoucres/Screenshot-1.png)

### 2. `robots.txt` lists the disallowed paths

`robots.txt` is meant to tell crawlers what to *skip* — but to an attacker it's a map of
exactly the endpoints the devs wanted hidden:

```
User-agent: *
Disallow: /admin
Disallow: /staff
Disallow: /internal
Disallow: /backup
Disallow: /api/grades      <-- interesting
Disallow: /_/
Disallow: /static/uploads/
```

![robots.txt disallow list](Resoucres/Screenshot-2.png)

`/api/grades` stands out: the web UI shows grades as a tidy list, but the raw API behind it
is worth inspecting — APIs often return more fields than the page renders.

---

## How I exploited it

I requested the endpoint directly with my own `jdoe` session cookie (logged out it just
redirects to `/login`):

```
GET /api/grades        (authenticated as jdoe)
```

The server responded **200** with jdoe's grades and project records as JSON. Every record
belongs to the same student id (`z4p1cnx47mfy50f` — jdoe), so the data *is* correctly
scoped to the logged-in user. The problem is **what each record contains**: alongside the
expected `score` / `project` fields, the "Darkly" security project row carries an internal
`flag` field — something the web page never shows:

```json
{
  "collectionName": "grades",
  "expand": {
    "project": { "name": "Darkly", "module": "Security", "difficulty": "god", ... }
  },
  "flag": "FLAG{md5_1s_4_n4m3pl4t3_n0t_4_l0ck}",
  "score": 0,
  "student": "z4p1cnx47mfy50f"
}
```

![/api/grades JSON exposing the internal flag field](Resoucres/Screenshot-3.png)

The UI filtered this field out before rendering; the API did not — so hitting the endpoint
raw reveals it.

---

## Why it matters

- **The API over-shares.** It returns the backend record as-is, including internal fields
  (`flag`, raw collection/record ids) that no client is meant to see. Hiding a field in the
  frontend is not security — anyone can open the API or DevTools and read the raw response.
- **Security by obscurity.** The only thing "protecting" the route was keeping it off the
  UI and listing it in `robots.txt`. `robots.txt` is public and *advertises* the path
  rather than hiding it.
- **Pattern risk.** If sensitive data leaks here, the same "return the whole DB record"
  habit likely leaks it on other endpoints too (emails, password hashes, roles, tokens).

## How to fix it

- **Return a response DTO, not the raw record.** Explicitly serialize only the fields the
  client needs (`score`, `project`, `updated`) and never include internal fields in any API output.
- **Keep secrets server-side.** Values the frontend must not see should never be sent to
  the browser at all — filter them at the API layer, not in the UI.
- **Don't rely on `robots.txt` for secrecy.** It's a crawler hint, not access control.
- **Don't leak hints in error pages.** The 404 page should not enumerate internal routes.

# Unverified Password Reset → Account Takeover

**Flag:** `FLAG{r3s3t_t0k3n_w4s_just_md5_lol}`

The password reset token is just `md5(email)` — predictable, never emailed, never
expires. Knowing a user's email is enough to take over their account.

Here is how I found it, step by step.

---

### 1. A forum post tips me off

On the Forum, a post complains that the "forgot password" flow is broken.

![Forum list](Resources/Screenshot-1.png)

Opening it, `benjamin` says the reset link worked instantly with **no email**, and
that the token was *"literally the md5 of my email address."* `dorian` confirms:
*"the reset token is just md5(email)? that's a master key for every account."*

![Forum post](Resources/Screenshot-2.png)

### 2. I grab the victim's email

Benjamin's public profile shows his email: **`benjamin@student.42.tech`**.

![Benjamin profile](Resources/Screenshot-3.png)

### 3. I trigger the reset

The reset page just asks for an email. The server hands back a token in the URL —
and that token is `md5(benjamin@student.42.tech)`.

![Reset password](Resources/Screenshot-4.png)

### 4. I set a new password and log in

Using that token I set the password to `qwerty`. Login shows **"Password updated"**
and lets me in as Benjamin.

![Login as benjamin](Resources/Screenshot-5.png)

### 5. I'm in

Logged in as Benjamin Aubry.

![Dashboard](Resources/Screenshot-6.png)

### 6. I open his settings

Profile → Edit profile → Profile settings.

![Profile](Resources/Screenshot-7.png)

### 7. The flag

The *Account recovery code* is sitting on the settings page:

![Flag](Resources/Screenshot-8.png)

```
FLAG{r3s3t_t0k3n_w4s_just_md5_lol}
```

---

## Why it's bad

Anyone can reset **any** account's password knowing only the (public) email —
no mailbox access, no interaction.

## Fix

- Use a random, unguessable token from a CSPRNG — never `md5(email)`.
- Email the reset link; never return the token in the URL.
- Make tokens single-use and short-lived.
